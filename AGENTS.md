# AGENTS.md

Guidance for coding agents (and people) working on `streamlit-livekit`, a Python library that adds real-time voice conversations with a LiveKit agent to a Streamlit app. See [README.md](README.md) for what it does and how to use it.

## Layout

- `streamlit_livekit/__init__.py`: the Python API. `voice_agent()` creates a LiveKit access token that dispatches the agent to a new room, mounts the component, and returns a `VoiceAgentResult`.
- `streamlit_livekit/frontend/voice_agent.{html,css,js}`: the browser side. It loads `livekit-client` from jsDelivr, joins the room, publishes the microphone, and draws the meters and transcript.
- `streamlit_livekit/pyproject.toml`: the component manifest. It declares `asset_dir`, which Streamlit serves the CSS and JS from. It isn't a second project.
- `example/streamlit_app.py`: the example app the README points to.
- `tests/`: pytest tests for the Python side.

## Tooling

- Use `uv`: `uv sync`, `uv run pytest`, `uv run ruff format`, `uv run ruff check`.
- Run the formatter and linter before every commit. CI (`.github/workflows/ci.yml`) fails on either, and runs the tests on Python 3.10 to 3.13.
- The library supports Python 3.10+, so don't use syntax or standard-library modules newer than that (for example `tomllib`, added in 3.11) in `streamlit_livekit/`.

## Things that aren't obvious

- **Components v2 registration is lazy.** `_component()` registers the component on first use, because Streamlit only reads the `asset_dir` manifest when its server starts. Registering at import time breaks `import streamlit_livekit` outside `streamlit run`, including in tests.
- **`html=` takes markup, not a path.** Streamlit resolves `css=` and `js=` against `asset_dir`, but treats `html=` as literal markup, so the Python side reads the HTML file and passes its contents.
- **The JS runs again only when `data` changes.** The frontend keeps one instance per mount in a `WeakMap` and updates it in place. It reports back with `setStateValue` (`connection_state`, `transcript`) and `setTriggerValue` (`new_conversation`). In Python, each one needs an `on_<key>_change` callback.
- **One room per conversation.** LiveKit only dispatches an agent when a room is created, so every conversation gets a fresh room and token. That's also why `metadata` is fixed once a conversation starts.
- **Transcript lines are final only after the stream ends.** The `lk.transcription_final` attribute arrives in the text stream's trailer and is merged into `reader.info.attributes` after the stream closes, so read it after the loop, not before.
- **Only final transcript lines go back to Python,** so Streamlit doesn't rerun on every partial word. The panel itself shows partial words.
- **`livekit-client` is pinned** in `LIVEKIT_CLIENT_URL` in `voice_agent.js`. Change the version deliberately and test a real conversation afterwards.

## Testing a change

- `uv run pytest` covers the token, metadata, and transcript formatting. It can't cover the browser side.
- For frontend changes, run a real conversation: start an agent with `lk agent dev --deployment local-dev`, then `uv run streamlit run example/streamlit_app.py`. JS and CSS edits show up on page reload. Python edits need a restart of `streamlit run`.

## Releasing

- The version lives in two files: `pyproject.toml` and `streamlit_livekit/pyproject.toml`. Bump both, to the same value.
- Releases are patch bumps within 0.1.x (0.1.2, 0.1.3, ...) unless the maintainer asks for something else.
- Publishing a GitHub release whose tag is `v` plus the version runs `.github/workflows/publish.yml`. It runs CI first, checks the tag and the classifiers, builds, and uploads to PyPI with trusted publishing. Only a maintainer publishes releases.
