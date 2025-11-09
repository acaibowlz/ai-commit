# ai-commit

`ai-commit` is a Bash script that generates Conventional Commit messages for your staged Git changes using OpenAI's API.

## Features

![ai-commit](https://raw.githubusercontent.com/hengtseChou/ai-commit/refs/heads/main/.github/assets/screenshot-1.png)

- **Automated Commit Messages**: Generates commit messages in the Conventional Commits format.
- **Customizable**: Choose from your favorite model provider.

## Installation

1. Clone the repository or download the script.
2. Ensure the script is executable:
   ```bash
   chmod +x ai-commit
   ```
3. Move it to a directory in your `PATH`, e.g.:
   ```bash
   mv ai-commit /usr/local/bin/
   ```

## Usage

1. Stage your changes:
   ```bash
   git add <files>
   ```
2. Run the script:
   ```bash
   ai-commit
   ```
3. Select a commit message from the suggestions.

## Configuration

The script initializes a configuration file at `~/.config/ai-commit/config` with the following defaults:

```bash
OPENAI_API_KEY=""
MODEL="gpt-4o-mini"
API_URL="https://api.openai.com/v1/chat/completions"
N_CANDIDATES=5
MAX_DIFF_CHARS=20000
COMMIT_AFTER_PICK=true
```

- **OPENAI_API_KEY**: Your OpenAI API key (prompted if not set).
- **MODEL**: AI model to use.
- **N_CANDIDATES**: Number of commit message suggestions.
- **MAX_DIFF_CHARS**: Maximum diff size for the prompt.
- **COMMIT_AFTER_PICK**: Automatically commit after selecting a message.

## Dependencies

Ensure the following tools are installed:

- `git`
- `curl`
- `jq`
- `gum`

## License

This project is licensed under the **MIT License**.
