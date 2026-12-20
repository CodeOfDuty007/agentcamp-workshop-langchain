# Build a chat agent with LangChain and Chainlit

![A chat message travels from a conversation to a model and two connected tools](docs/workshop.svg)

**AgentCamp 2026 · Beginner workshop · 90 minutes**

Start with one response from GitHub Models. Stream it into a Chainlit chat, add a weather tool, then let the agent look up LangChain documentation through the Model Context Protocol (MCP).

[Prerequisites](docs/00-prerequisites.md) · [Workshop chapters](SUMMARY.md) · [Reference code](solutions/) · [Troubleshooting](docs/99-troubleshooting.md)

## Run a reference solution

Use Python 3.10 or later and your own GitHub Models access. Work from this repository's root. For a guided build from a blank directory, start with [phase 1](docs/01-environment.md) instead.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

Set `GITHUB_TOKEN` in the local `.env` file following [the GitHub Models guide](docs/02-github-models.md). Add `WEATHER_API_KEY` for the weather demo in phases 5 and 6. Keep both values private. Usage and rate limits depend on the provider.

```sh
python solutions/phase-02/test_github_models.py
chainlit run solutions/phase-03/app.py -w
```

The first command requests a short greeting. The second starts the chat UI. Use the local URL printed by Chainlit. Once a reply streams into the window, stop the server with Ctrl+C and try a later phase.

## Workshop route

| Time | Guide | Checkpoint |
| ---: | --- | --- |
| 5 min | [0 · Prerequisites](docs/00-prerequisites.md) | Verify Python and account access |
| 10 min | [1 · Environment](docs/01-environment.md) | Activate the environment and import the dependencies |
| 10 min | [2 · GitHub Models](docs/02-github-models.md) | [Receive a model response](solutions/phase-02/test_github_models.py) |
| 15 min | [3 · Chainlit](docs/03-chainlit-basics.md) | [Stream a reply](solutions/phase-03/app.py) |
| 15 min | [4 · LangChain](docs/04-langchain.md) | [Create the agent](solutions/phase-04/app.py) |
| 20 min | [5 · Tool calling](docs/05-tool-calling.md) | [Look up the weather](solutions/phase-05/) |
| 15 min | [6 · MCP](docs/06-mcp-integration.md) | [Connect the documentation server](solutions/phase-06/) |

## The final exercise

```sh
cd solutions/phase-06
chainlit run app.py -w
```

Try “What's the weather in Delhi?” and “How does LangChain define a tool?” Watch which tool the agent selects for each question. The second request needs network access to the LangChain documentation server.

For a live session, verify the model and weather service beforehand. If a participant gets stuck, compare their files with the matching phase in [solutions/](solutions/) before moving on.

## Credits and license

This is a fork of [indcoder's AgentCamp workshop](https://github.com/indcoder/agentcamp-workshop-langchain). The upstream workshop materials are offered under the MIT License.
