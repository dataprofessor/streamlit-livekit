# streamlit-livekit

`streamlit-livekit` is a Python library that adds real-time voice conversations with a [LiveKit](https://livekit.io/) agent to your [Streamlit](https://streamlit.io/) app.

Here it is in action: the user enters their name, starts a conversation, and asks the agent a question.

<img src="https://raw.githubusercontent.com/dataprofessor/streamlit-livekit/main/docs/demo.gif" width="550">

## How it works

The library gives you one function, `voice_agent()`, built with [Streamlit custom components (v2)](https://docs.streamlit.io/develop/api-reference/custom-components/st.components.v2.component). Call it, and your app shows a panel with:

- Start, End, and Mute buttons, plus a New conversation button once a call ends.
- Audio meters for you and the agent, plus the [agent's state](https://docs.livekit.io/frontends/build/agent-state/) (listening, thinking, or speaking).
- A live [transcript](https://docs.livekit.io/agents/multimodality/text/) of both sides.

The panel matches your app's light, dark, or [custom theme](https://docs.streamlit.io/develop/concepts/configuration/theming).

Behind the scenes, Python only creates an [access token](https://docs.livekit.io/frontends/authentication/tokens/). The token [dispatches your agent](https://docs.livekit.io/agents/server/agent-dispatch/) to a fresh [room](https://docs.livekit.io/intro/basics/rooms-participants-tracks/) for each conversation. The audio itself streams directly between the browser and LiveKit through [`livekit-client`](https://github.com/livekit/client-sdk-js).

## Installation

```console
pip install streamlit-livekit
```

You'll need Python 3.10+ and Streamlit 1.51+, plus a [LiveKit Cloud](https://cloud.livekit.io/) project (or a self-hosted LiveKit server) and an agent built with [LiveKit Agents](https://docs.livekit.io/agents/). The Quickstart below sets up both.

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

   The starter registers its agent under the name `my-agent`, which is the name your app will ask for.

3. Start the agent on your machine, under a deployment named `local-dev`:

   ```console
   cd my-agent
   lk agent dev --deployment local-dev
   ```

   If you didn't let `lk agent init` install the agent's dependencies, run `uv sync` first.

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

6. Save the following code snippet as `app.py`, then run `streamlit run app.py`:

   ```python
   import streamlit as st
   from streamlit_livekit import voice_agent

   st.title("Voice agent")
   voice_agent("my-agent", deployment="local-dev")
   ```

Open http://localhost:8501, click **Start conversation**, allow microphone access, and say hello.

## Example app

This section builds up an app step by step. It starts with the smallest useful app, then covers credentials, a local agent, and passing context, and ends with the complete example in this repo, which puts all of them together.

### A minimal app

This snippet is a complete Streamlit app. It shows the voice panel for an agent named `my-agent`, displays the conversation's state and transcript as they update, and adds a button that lets the user download the transcript:

```python
import streamlit as st
from streamlit_livekit import voice_agent

# "my-agent" is the name your agent registers under on LiveKit. You choose it
# in the agent's code, e.g. @server.rtc_session(agent_name="my-agent").
# LiveKit sends the agent with that name into each new conversation, so the
# two must match. Otherwise no agent joins and the panel keeps waiting.
result = voice_agent("my-agent")

st.write(result.state)  # "idle" | "connecting" | "connected" | "ended"
st.write(result.transcript)  # [{"role": "user" | "agent", "text": "..."}]

# Let the user save the conversation
st.download_button("Export transcript", result.to_text(), file_name="transcript.txt")
```

### Setting your credentials

`voice_agent()` reads your LiveKit credentials from three environment variables:

- `LIVEKIT_URL`: your project's WebSocket URL, which looks like `wss://your-project.livekit.cloud`.
- `LIVEKIT_API_KEY` and `LIVEKIT_API_SECRET`: an API key pair for that project.

All three are in your project's settings on [LiveKit Cloud](https://cloud.livekit.io/). With the [LiveKit CLI](https://docs.livekit.io/intro/basics/cli/), `lk project list` shows the URL, and `lk app env -w` writes all three to a `.env.local` file.

Set them before you run the app:

```console
export LIVEKIT_URL="wss://your-project.livekit.cloud"
export LIVEKIT_API_KEY="your-api-key"
export LIVEKIT_API_SECRET="your-api-secret"
streamlit run streamlit_app.py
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

### Talking to an agent on your machine

While you develop, run your agent and the Streamlit app side by side, each in its own terminal.

1. In your agent's project folder, start the agent under a named deployment:

   ```console
   lk agent dev --deployment local-dev
   ```

   Without `--deployment`, `lk agent dev` registers under a random `dev-...` name that your app can't know in advance.

2. In your Streamlit app's code (for example `streamlit_app.py`), pass the same deployment name to `voice_agent()`:

   ```python
   result = voice_agent("my-agent", deployment="local-dev")
   ```

3. In a second terminal, run the app:

   ```console
   streamlit run streamlit_app.py
   ```

Once your agent is deployed to LiveKit Cloud (see [Deploying to production](#deploying-to-production)), leave `deployment` empty to reach it, and you don't need `lk agent dev`.

### Passing context to your agent

Use `metadata` to send the agent anything it should know, such as the user's name, a persona picked in the sidebar, or the app's settings:

```python
name = st.text_input("Your name")
persona = st.selectbox("Persona", ["Friendly", "Concise", "Pirate"])

voice_agent("my-agent", metadata={"user_name": name, "persona": persona})
```

When a conversation starts, the dict reaches the agent as JSON job metadata. Read it in the agent's entrypoint:

```python
import json


@server.rtc_session(agent_name="my-agent")
async def my_agent(ctx: JobContext):
    context = json.loads(ctx.job.metadata or "{}")
    user_name = context.get("user_name")
    ...
```

LiveKit dispatches the agent when a conversation's room is created, so the metadata is fixed at that moment. If you change it while the panel is idle, the panel picks up the new value right away. If you change it during or after a conversation, the current call is left alone and the new value applies to the next one.

[LiveKit simulations](https://docs.livekit.io/testing/simulations/) can't set job metadata. To keep your agent testable, put the same values in each scenario's `userdata`, and have the agent read them from `ctx.simulation_context()` during a simulation.

### Running the full example

[`example/streamlit_app.py`](example/streamlit_app.py) combines everything above: the minimal app, a local agent on the `local-dev` deployment (set by the `AGENT_DEPLOYMENT` constant at the top of the file), and a name field whose value it sends to the agent as `metadata`. It also shows the room, deployment, and state under the panel. To run it:

1. Copy `example/.streamlit/secrets.toml.example` to `example/.streamlit/secrets.toml` and fill in your LiveKit credentials.
2. In your agent's project folder, start the agent:

   ```console
   lk agent dev --deployment local-dev
   ```

3. In a second terminal, run the app:

   ```console
   cd example
   streamlit run streamlit_app.py
   ```

## API

`voice_agent(agent_name, *, deployment="", metadata=None, url=None, api_key=None, api_secret=None, room_prefix="streamlit", token_ttl=timedelta(minutes=15), key="voice_agent")`

It returns a `VoiceAgentResult`:

| Field / method | Description |
|---|---|
| `state` | `"idle"`, `"connecting"`, `"connected"`, or `"ended"` |
| `transcript` | Final lines so far, as `[{"role": "user" \| "agent", "text": ...}]` |
| `room` | The LiveKit room for the current conversation |
| `to_text()` | The transcript as plain text, one `You:` or `Agent:` line per turn |

LiveKit only dispatches an agent when a room is created, so every conversation gets its own room. When the user clicks "New conversation", the panel asks Python for a fresh room and token.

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
