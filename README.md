# Project Template

This is a starter template for torq TypeScript/Node.js projects. It includes:

- **TypeScript** with strict type checking
- **Bun** for fast builds and testing
- **ESLint** with TypeScript and JSDoc rules
- **Prettier** for code formatting
- **Husky** for git hooks
- **commitlint** for conventional commit validation
- **validate-branch-name** for semantic branch naming
- **semantic-release** for automated versioning and npm publishing
- **GitHub Actions** CI/CD workflows

## Quick Start

1. Use this template to create a new repository
2. Clone and install dependencies:
   ```bash
   git clone https://github.com/your-org/your-project.git
   cd your-project
   bun install
   ```
3. Configure `.env` with GitHub App credentials (for publishing)
4. Create a feature branch:
   ```bash
   git checkout -b feat/1-your-feature
   ```
5. Make changes and commit:
   ```bash
   git add .
   git commit -m "feat(scope, #1): your feature description"
   ```
6. Push and create a PR:
   ```bash
   git push -u origin feat/1-your-feature
   ```

## Scripts

- `bun run build` - Build TypeScript (types, ESM, CJS)
- `bun run test` - Run tests
- `bun run lint` - Check code quality
- `bun run format` - Auto-format code
- `bun test` - Run Bun's test runner
- `npm run prepare` - Install git hooks (auto-runs on install)

## Git Workflow

### Branch Naming

Branches must follow: `<type>/<ticket_id>-<description>`

Examples:
- `feat/1-add-feature`
- `fix/42-resolve-bug`
- `chore/99-upgrade-deps`

Allowed types: `feat`, `fix`, `chore`, `docs`, `test`, `refactor`, `perf`

### Commit Messages

All commits must follow conventional commits:

```
feat(scope): description

Optional body explaining the change.

Addresses #1
```

**Rules:**
- Type required: `feat`, `fix`, `perf`, `chore`, `docs`, `refactor`, `test`
- Scope required (e.g., `api`, `types`, `core`)
- Ticket ID in footer: `Addresses #123`

## Publishing

When merged to `main`, semantic-release automatically:
1. Analyzes commits
2. Determines version (major/minor/patch)
3. Updates CHANGELOG.md
4. Publishes to npm
5. Creates GitHub release

No manual steps needed!

## Environment Setup

Copy `.env.example` to `.env` and add:
```env
GITHUB_APP_ID=your-app-id
GITHUB_APP_PRIVATE_KEY_PATH=/path/to/private-key.pem
GITHUB_INSTALLATION_ID=your-installation-id
```

This is needed for publishing to work.

## Troubleshooting

**Hooks not running?**
```bash
npm run prepare  # Re-install hooks
```

**Branch validation failing?**
Check branch name matches: `<type>/<ticket_id>-<description>`

**Commit validation failing?**
Check commit message has scope: `type(scope): message`

## License

MIT
