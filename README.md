# Claude Vibes

Exploring ways to dev in a container with multiple configs, and shared subagents

## Dockerfile

See https://docs.claude.com/en/docs/claude-code/devcontainer

## Usage

Designed for many workspaces use via

- copy example.env to .env
- copy docker-compose.example.workspace.yml to docker-compose.your-project.example.workspace.yml
- Update the config so:
  - output points to your working repo
  - input points to any repos you want to allows the agent to read. make sure to add `:ro` if you want them to be read only
- `docker compose -f docker-compose.your-project.workspace.yml run vibes bash`
- This will open up bash where you can start using `claude`
