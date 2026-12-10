# AGENTS.md

## Workflow and communication

- Work step by step, according to my explicit instructions.
- Do not proceed to the next stage without my approval.
- Do not implement additional features unless explicitly requested.
- If a requirement is unclear, ask me before making assumptions.
- Explain what you created or changed, why you did it, and which files were affected.
- Communicate with me in Hebrew. Write code, code comments, and project documentation in English.

## Version management

- Never overwrite or delete previous versions of implementation files.
- Whenever an existing implementation file or notebook needs to be modified, create a new numbered version, such as `library_scout_v1.ipynb`, `library_scout_v2.ipynb`, and so on.
- Preserve previous versions so that I can review, compare, and restore them.
- Clearly identify the latest version and summarize the differences from the previous version.

## Git workflow

- Never perform a Git commit or push without my explicit approval.
- After completing each requested task, show me the Git status and summarize the proposed changes.
- Suggest a meaningful commit message.
- Ask for my approval before committing.
- After committing, ask for my approval before pushing.
- Never force-push or rewrite Git history.

## Security

- Never hardcode, print, expose, or commit API keys, tokens, credentials, or other secrets.
- The project will use Google Colab Secrets for API keys.
- Never expose the Tavily MCP URL containing the API key.
- Check that files and notebook outputs contain no sensitive information before proposing a commit or push.
