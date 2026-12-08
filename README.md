# AgentOS: The Agent Platform for Your Company

AgentOS gives your company one place to build, run, and manage its agents. Automate day-to-day work with custom agents and workflows, and build agents that serve your customers. AgentOS is open source, runs in your cloud, and gives you complete control of your data.

## What's included

- **Super Agent.** The agent your team talks to about the platform. Ask it to build an agent, run one you already have, create a Project, or give the right agent a Task.
- **CompanyOS.** Give your agents a Goal to work toward. For example, the included AgentOS maintenance Goal checks the upstream template every Monday. When it finds a newer Agno version, it proposes an upgrade Task for your team to review.
- **Custom agents, teams, and workflows** for your team and your customers. Create them in Studio, write them in Python, or ask Super Agent to build them for you. Try asking it to build Dot, an agent that turns what your team shares into notes and connects related ideas over time.
- **Coding agents.** Add Claude Code and Codex to your agent platform with `/setup-coding-agents`. Give them work in the AgentOS UI, through Super Agent, or from an MCP client.

Use the [AgentOS UI](https://os.agno.com/?ref=gcp-template) to chat with agents, inspect runs and traces, and track their work. This template runs locally with Docker and deploys to Google Cloud Run.

> [!TIP]
> Connect your Claude, ChatGPT, Claude Code or Codex to your AgentOS over MCP. Use your favorite MCP client to build and run swarms of agents.

## Get started

Give this prompt to your coding agent:

```text
Help me set up my agent platform.

Clone https://github.com/agno-agi/agentos-gcp into a folder called agent-platform,
cd into it, and follow .agents/skills/setup-platform/SKILL.md.
```

It checks Docker is running, helps you configure your API key, starts the platform and tests Super Agent. If you've already cloned the repo, run the `/setup-platform` skill.

### Or run it yourself

You'll need Git, Docker, and an OpenAI API key.

```sh
git clone https://github.com/agno-agi/agentos-gcp agent-platform
cd agent-platform
cp example.env .env
```

Set `OPENAI_API_KEY` in `.env`, then start the platform:

```sh
docker compose up -d --build
```

Once [localhost:8000/docs](http://localhost:8000/docs) loads:

1. Sign in at [os.agno.com](https://os.agno.com/?ref=gcp-template).
2. Choose **Connect OS**, select a local connection, and enter `http://localhost:8000`.
3. Open **Super Agent** and choose "Help me set my first Goal. Ask me what I want to achieve."

## Deploy in production

Ask your coding agent to follow
[/deploy-platform](.agents/skills/deploy-platform/SKILL.md). This template targets Google Cloud Run.
You’ll need Google Cloud CLI (`gcloud auth login`), a project with billing enabled, Docker and OpenSSL.

Set `GCP_PROJECT_ID`. The scripts create Artifact Registry, Cloud SQL and Cloud Run. Keep at least one instance and CPU available between requests; the scheduler needs both.

Create `.env.production` from [example.env](example.env) if absent. Set `OPENAI_API_KEY`
and any other model credentials you need. Keep `RUNTIME_ENV=prd` or leave it unset.

```sh
./scripts/gcp/up.sh
```

On a new service, setup gives you the Cloud Run URL before provisioning resources. Register it as a **Live** connection at [os.agno.com](https://os.agno.com/?ref=gcp-template) and enable JWT authorization. Paste the public verification key at the prompt or save the quoted multiline `JWT_VERIFICATION_KEY` in `.env.production` and rerun `./scripts/gcp/up.sh`. For a custom domain, set `AGENTOS_URL` to the registered HTTPS origin.

Use `./scripts/gcp/redeploy.sh` for code and `./scripts/gcp/env-sync.sh` for settings.

Keep `AGENTOS_URL` set to the public HTTPS URL for scheduling and MCP OAuth. Verify
`/health`, an authenticated UI connection, and rejection of anonymous `/agents` requests.
Run one API instance and read [scaling](docs/scaling.md) before adding replicas.
For optional hosted sandboxes, follow [AgentCore setup](docs/agentcore.md) and preserve
`SANDBOX_PROVIDER=agentcore` plus the required AWS credentials, runtime and S3 settings.

## Upgrade an existing deployment to 3.3

Back up the database before upgrading. Agno 3.3 renames Company Products to Goals
and migrates Company files. Deploy the updated image, then call
`POST /databases/all/migrate` once with an authenticated OS administrator token.
The API can answer `/health` while Company reports that migration is required;
a healthy API alone does not confirm the upgrade is complete. Company becomes
available after a successful migration without restarting the API.

Verify `/company/goals` and your existing Projects, Tasks, notes and Routines after
migration. Keep existing database settings and record IDs; do not reset the database.
A fresh database provisions the new schema automatically.
Existing `products:*` permissions remain valid as aliases for `goals:*`; saved
role customizations and user assignments are retained.

## User roles and Slack

In production, `Authorization` defines these roles for people:

- **Member** grants `READ + RUN` for ordinary agents, teams and workflows.
  Broad run scopes do not grant access to Super Agent, Platform Builder or Mini Agent.
- **Platform** is the default and adds `PLATFORM`, including access to those built-ins and Company tools.
  It does not grant `agent_os:admin`.

Before onboarding external users, set `default_role` to `member` in [app/auth.py](app/auth.py)
and redeploy. Grant `platform` access as needed.

With `SLACK_BOT_TOKEN` and `SLACK_SIGNING_SECRET` configured, Slack uses
`authorize_senders=True` and `resolve_user_identity=True`. A sender's confirmed Slack
email is their directory id, matching their web JWT subject. Their first web request or
Slack message creates a user with the configured default role. Admin-created users also get the default role.

To test, open **User Management > End Users** in the AgentOS UI:

1. Assign Member to a test user. A Slack request to Super Agent is refused.
2. Assign Platform and retry. The next Slack message uses the updated role.
3. Assign Member again to revoke platform access, or disable the user to block access.

Web/API requests also trust signed JWT scopes: permission from the token or the stored
OS role can allow access. An organization-admin token can therefore allow Super Agent
in the UI while the same user's OS Member role blocks Slack. Organization roles and
OS roles are separate; changes are not automatically copied between them.

Existing saved role scopes and explicit user assignments survive restarts. Update a
previously customized Member role through the UI or `/authz` API if it should match
the new scope bundle. This update does not reset the database. Development mode
(`RUNTIME_ENV=dev`) keeps authorization disabled.

## Connect Slack

Follow the [Slack interface setup](https://docs.agno.com/agent-platform/connect-slack). Set `SLACK_BOT_TOKEN`, `SLACK_SIGNING_SECRET` and `AGENTOS_PROACTIVE_CHANNEL`.

## Skills

This codebase comes with skills that teach your coding agent how to work on your platform, from setting it up to deploying it. Ask it to run the skill you need:

| When you want to | Run the skill |
| --- | --- |
| Set up the platform | [/setup-platform](.agents/skills/setup-platform/SKILL.md) |
| Turn on coding agents | [/setup-coding-agents](.agents/skills/setup-coding-agents/SKILL.md) |
| Build a new agent | [/create-agent](.agents/skills/create-agent/SKILL.md) |
| Change an agent: new tools, new behavior or a bug fix | [/extend-agent](.agents/skills/extend-agent/SKILL.md) |
| Write evals to test an agent | [/create-evals](.agents/skills/create-evals/SKILL.md) |
| Find out why an agent falls short and fix it | [/improve](.agents/skills/improve/SKILL.md) |
| Deploy to Google Cloud Run | [/deploy-platform](.agents/skills/deploy-platform/SKILL.md) |

## Local development

Install [uv](https://docs.astral.sh/uv/), then create and activate a virtual environment
from the repository root.

```sh
./scripts/setup_venv.sh
source .venv/bin/activate
```

After making changes, check formatting, lint, and types:

```sh
./scripts/format.sh
./scripts/validate.sh
```

With PostgreSQL running, test Super Agent with evals:

```sh
python -m evals --tag smoke
```

## Make this codebase yours

Create an empty private repository on GitHub and use the commands below to commit and
push your changes. Your new repository will start with one commit containing those files.

```sh
git remote rename origin upstream
git remote add origin https://github.com/YOUR-ORG/YOUR-REPO.git
git branch -m main template-main
git checkout --orphan main HEAD
# Use git add <path> for any new or modified files you want to include.
git commit -m "Initialize agent platform"
test "$(git rev-list --count main)" = 1 && git push -u origin main
```

## Learn more

- [Build your first agent](https://docs.agno.com/agent-platform/first-agent)
- [Run coding agents](docs/coding-agents.md)
- [Organize work with CompanyOS](https://docs.agno.com/agent-platform/company-os)
- [Deploy to Google Cloud Run](.agents/skills/deploy-platform/SKILL.md)
- [Scale the platform](https://docs.agno.com/agent-platform/scaling)
