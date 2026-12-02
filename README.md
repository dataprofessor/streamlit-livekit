# streamlit-livekit

`streamlit-livekit` is a Python library that adds real-time voice conversations with a [LiveKit](https://livekit.io/) agent to your [Streamlit](https://streamlit.io/) app.

Here it is in action: the user enters their name, starts a conversation, and asks the agent a question.

<img src="https://raw.githubusercontent.com/dataprofessor/streamlit-livekit/main/docs/demo.gif" width="550">

## How it works

### What your app gets

The library gives you one function, `voice_agent()`, built with [Streamlit custom components (v2)](https://docs.streamlit.io/develop/api-reference/custom-components/st.components.v2.component). Call it, and your app shows a panel with:

- Start, End, and Mute buttons, plus a New conversation button once a call ends.
- Audio meters for you and the agent, plus the [agent's state](https://docs.livekit.io/frontends/build/agent-state/) (listening, thinking, or speaking).
- A live [transcript](https://docs.livekit.io/agents/multimodality/text/) of both sides.

The panel matches your app's light, dark, or [custom theme](https://docs.streamlit.io/develop/concepts/configuration/theming).

### Behind the scenes

Python's only job is to create an [access token](https://docs.livekit.io/frontends/authentication/tokens/). The audio never passes through your Streamlit server. The diagram below follows one conversation:

1. Your Streamlit script calls `voice_agent()`, which creates the token and hands it to the voice panel in the browser.
2. The panel uses the token to join a fresh LiveKit [room](https://docs.livekit.io/intro/basics/rooms-participants-tracks/), created for this conversation.
3. The token also tells LiveKit to [dispatch your agent](https://docs.livekit.io/agents/server/agent-dispatch/), by its `agent_name`, to the same room. From then on, audio and transcript text flow both ways between the browser and the agent, through [`livekit-client`](https://github.com/livekit/client-sdk-js) and the room.
4. As the conversation goes on, the panel sends its state and each finished transcript line back to Python, where you read them as `result.state` and `result.transcript`.

<img src="https://raw.githubusercontent.com/dataprofessor/streamlit-livekit/main/docs/architecture.png" alt="Architecture: the Streamlit script sends a token to the voice panel in the browser; the panel streams audio to a LiveKit Cloud room, which dispatches the voice agent and relays audio and text with it; the panel returns state and transcript to VoiceAgentResult in Python." width="900">

## Installation

```console
pip install streamlit-livekit
```

You'll need Python 3.10+ and Streamlit 1.51+, plus a [LiveKit Cloud](https://cloud.livekit.io/) project (or a self-hosted LiveKit server) and an agent built with [LiveKit Agents](https://docs.livekit.io/agents/). The Quickstart below sets up both.

## API

Here's the API in action: a minimal app that shows the voice panel, displays the conversation's state and transcript as they update, and lets the user download the transcript.

```python
import streamlit as st
from streamlit_livekit import voice_agent

st.title("Voice agent")

# "my-agent" must match the agent_name in your agent's code. "local-dev" is the
# deployment from `lk agent dev --deployment local-dev`; leave it out to reach
# the agent you deployed to LiveKit Cloud.
result = voice_agent("my-agent", deployment="local-dev")

st.write(result.state)  # "idle" | "connecting" | "connected" | "ended"
st.write(result.transcript)  # [{"role": "user" | "agent", "text": "..."}]

# Let the user save the conversation
st.download_button("Export transcript", result.to_text(), file_name="transcript.txt")
```

`voice_agent()` draws the voice panel and reports what happens in it. Each time Streamlit runs your script, it:

1. Reads your LiveKit credentials, from the arguments or the environment variables in [Credentials](#credentials). It raises a `ValueError` naming any that are missing.
2. Creates an access token for a new room, unless the current conversation already has one. The token asks LiveKit to dispatch the agent named `agent_name`, on the given `deployment`, with your `metadata`.
3. Shows the panel and returns a `VoiceAgentResult` with the conversation's latest state and transcript. Each change in the panel reruns your script, so the result is always current.

`agent_name` is the one argument you must pass. It's the name your agent registers with LiveKit, set in the agent's code by `@server.rtc_session(agent_name="...")`, and it tells LiveKit which agent to send into the room. If it doesn't match the name in your agent's code, no agent joins and the panel waits.

Every other argument is optional, and is passed by name (as in `deployment="local-dev"`) because of the `*` in the signature. The defaults let `voice_agent("my-agent")` on its own reach your agent on LiveKit Cloud, with your credentials read from the environment. Pass the others when you need to:

- `deployment`: to reach an agent running on your machine instead of on LiveKit Cloud.
- `metadata`: to send the agent context, such as the user's name.
- `url`, `api_key` and `api_secret`: to pass credentials directly, for example from `st.secrets`, instead of using environment variables.
- `room_prefix`, `token_ttl` and `key`: to change room names, how long a token lasts, or to show more than one panel on a page.

The full signature, with each default:

```python
voice_agent(
    agent_name,                         # the agent_name your agent registers with
    *,
    deployment="",                      # "" for LiveKit Cloud; "local-dev" for `lk agent dev --deployment local-dev`
    metadata=None,                      # context for the agent, as a dict (sent as JSON) or a string
    url=None,                           # defaults to LIVEKIT_URL
    api_key=None,                       # defaults to LIVEKIT_API_KEY
    api_secret=None,                    # defaults to LIVEKIT_API_SECRET
    room_prefix="streamlit",            # room names are this prefix plus a random suffix
    token_ttl=timedelta(minutes=15),    # how long the user has to start the conversation
    key="voice_agent",                  # give each panel its own key to show several on one page
)
```

Your agent reads `metadata` as `ctx.job.metadata`. It's fixed once a conversation starts: a change you make before the user clicks Start applies right away, and one made later applies to the next conversation.

The returned `VoiceAgentResult` has these fields:

| Field / method | Description |
|---|---|
| `state` | Where the conversation is: `"idle"` before the user clicks Start, and again if connecting fails; `"connecting"` while the browser loads `livekit-client` and joins the room; `"connected"` once the user is in the room and can talk (the agent may take a moment to join); and `"ended"` once the room disconnects, usually because the user clicked End, but also if the connection drops or the room is closed. Clicking "New conversation" starts again from `"idle"` with a fresh room. |
| `transcript` | Every finished line of the current conversation so far, in order, as a list of `{"role": "user" \| "agent", "text": "..."}` dictionaries. Words still being spoken show in the panel but arrive here only once the line is final. It resets to `[]` when a new conversation starts. |
| `room` | The name of the LiveKit room for the current conversation, such as `streamlit-3f9a1c0d2b7e`. Use it to find the session in LiveKit Cloud's logs and [Agent Observability](https://docs.livekit.io/testing/observability/). |
| `to_text()` | The transcript as plain text, one `You: ...` or `Agent: ...` line per turn, ready for `st.download_button` or saving to a file. |

LiveKit only dispatches an agent when a room is created, so every conversation gets its own room. When the user clicks "New conversation", the panel asks Python for a fresh room and token.

## Credentials

`voice_agent()` reads your LiveKit credentials from three environment variables:

- `LIVEKIT_URL`: your project's WebSocket URL, which looks like `wss://your-project.livekit.cloud`.
- `LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET`: an API key pair for that project.

All three are in your project's settings on [LiveKit Cloud](https://cloud.livekit.io/), and `lk project list` shows the URL. Step 5 of the [Quickstart](#quickstart) writes and loads them for you. To set them by hand instead:

```console
export LIVEKIT_URL="wss://your-project.livekit.cloud"
export LIVEKIT_API_KEY="your-api-key"
export LIVEKIT_API_SECRET="your-api-secret"
```

You can also pass them as arguments, for example from `.streamlit/secrets.toml`:

```toml
# .streamlit/secrets.toml
LIVEKIT_URL = "wss://your-project.livekit.cloud"
LIVEKIT_API_KEY = "your-api-key"
LIVEKIT_API_SECRET = "your-api-secret"
```

```python
result = voice_agent(
    "my-agent",
    url=st.secrets["LIVEKIT_URL"],
    api_key=st.secrets["LIVEKIT_API_KEY"],
    api_secret=st.secrets["LIVEKIT_API_SECRET"],
)
```

## Quickstart

This takes you from nothing to talking with a voice agent in your own Streamlit app. Steps 3 and 6 each keep running, so they get their own terminal.

1. Install the [LiveKit CLI](https://docs.livekit.io/intro/basics/cli/) and [uv](https://docs.astral.sh/uv/getting-started/installation/), which the agent uses to manage its dependencies:

   - **macOS:** `brew install livekit-cli uv`
   - **Linux:** `curl -sSL https://get.livekit.io/cli | bash`, then `curl -LsSf https://astral.sh/uv/install.sh | sh`
   - **Windows:** `winget install LiveKit.LiveKitCLI`, then `winget install astral-sh.uv`

2. Sign up for a free [LiveKit Cloud](https://cloud.livekit.io/) account if you don't have one, link it to the CLI, and create an agent from LiveKit's starter:

   ```console
   lk cloud auth
   lk agent init my-agent --template agent-starter-python
   ```

   The starter registers its agent under the name `my-agent`, set in its code by `@server.rtc_session(agent_name="my-agent")`. Your app asks LiveKit for an agent by that name, so the two must match. Otherwise no agent joins and the panel keeps waiting. If you bring your own agent, use the `agent_name` from its code instead.

3. Start the agent on your machine, under a deployment named `local-dev`:

   ```console
   cd my-agent
   lk agent dev --deployment local-dev
   ```

   Without `--deployment`, `lk agent dev` registers under a random `dev-...` name that your app can't know in advance. If you didn't let `lk agent init` install the agent's dependencies, run `uv sync` first.

4. In a second terminal, make a folder for your app and install the library:

   ```console
   mkdir my-app && cd my-app
   pip install streamlit-livekit
   ```

5. Write your LiveKit credentials to a `.env.local` file, and load them into the terminal (macOS and Linux):

   ```console
   lk app env -w
   set -a; source .env.local; set +a
   ```

   To set them another way, see [Credentials](#credentials).

6. Download the example app, [`example/streamlit_app.py`](example/streamlit_app.py), and run it:

   ```console
   curl -O https://raw.githubusercontent.com/dataprofessor/streamlit-livekit/main/example/streamlit_app.py
   streamlit run streamlit_app.py
   ```

   It asks LiveKit for the agent from step 2 (`AGENT_NAME = "my-agent"`) on the deployment from step 3 (`AGENT_DEPLOYMENT = "local-dev"`), both set at the top of the file. It also has a name field, which it sends to the agent so it can greet you by name, and an Export transcript button.

Open http://localhost:8501, click **Start conversation**, allow microphone access, and say hello.

When your agent is live on LiveKit Cloud, set `AGENT_DEPLOYMENT = ""`. See [Deploying to production](#deploying-to-production).

## Deploying to production

Going live takes two deployments: the agent on LiveKit Cloud, and the app wherever you host Streamlit.

1. **Deploy the agent.** From your agent's folder, create it on LiveKit Cloud the first time, and deploy new versions after that:

   ```console
   lk agent create
   lk agent deploy
   ```

   See [deploying agents](https://docs.livekit.io/deploy/agents/) for builds, secrets, and logs.

2. **Point the app at production.** Remove the `deployment` argument, so `voice_agent()` dispatches to the agent you just deployed:

   ```python
   voice_agent("my-agent")
   ```

3. **Deploy the app.** For example, on [Streamlit Community Cloud](https://streamlit.io/cloud):
   - Add `streamlit-livekit` to your app's `requirements.txt`.
   - Paste `LIVEKIT_URL`, `LIVEKIT_API_KEY`, and `LIVEKIT_API_SECRET` into the app's **Secrets** settings, in the same format as `secrets.toml`.

   Wherever you host it, serve the app over HTTPS: browsers only allow microphone access on HTTPS pages or `localhost`.

## Development

```console
git clone https://github.com/dataprofessor/streamlit-livekit
cd streamlit-livekit
uv sync
uv run streamlit run example/streamlit_app.py
```

The code lives in [`streamlit_livekit/`](streamlit_livekit/). The Python API is in `__init__.py`, and the browser side (HTML, CSS, and JS) is in `frontend/`. Streamlit serves the CSS and JS from the `asset_dir` declared in `streamlit_livekit/pyproject.toml`. Edits to the JS and CSS show up when you reload the page, but Python changes need a restart of `streamlit run`.

Run the tests with `uv run pytest`, and format and lint with `uv run ruff format` and `uv run ruff check`.

## Notes

- The browser loads `livekit-client` from jsDelivr the first time you start a conversation.
- Microphone access needs a secure context: `localhost` or HTTPS.
- `result.transcript` only receives finished lines, so Streamlit doesn't rerun on every partial word. The panel itself still shows words as they arrive.

## License

MIT
