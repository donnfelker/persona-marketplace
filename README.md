# Persona Marketplace

This is a sample plugin marketplace for testing different tools that use marketplaces. It contains creative writing persona plugins that generate content in distinct character voices.

## Plugins

| Plugin | Skills | Description |
|--------|--------|-------------|
| [writing-personas](./plugins/writing-personas/) | cowboy-writer, pirate-writer, robot-writer | Three creative writing personas for generating content in distinct character voices |

## Installation

### Claude Code CLI

```bash
claude plugin add https://github.com/donnfelker/persona-marketplace
```

### Manual Installation

Clone the repo and copy the plugin you want into your `.claude/plugins/` directory:

```bash
git clone https://github.com/donnfelker/persona-marketplace.git
cp -r persona-marketplace/plugins/writing-personas ~/.claude/plugins/writing-personas
```

## Usage

Once installed, simply ask Claude to write in a persona voice:

- **Cowboy**: "Write a story about space exploration like a cowboy would tell it"
- **Pirate**: "Explain how databases work in a pirate voice"
- **Robot**: "Write like a robot about the best vacation spots"

## License

MIT
