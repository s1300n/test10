# AGENTS.md

## Cursor Cloud specific instructions

This is currently an empty repository (`test10`) with no applications, services, dependencies, build systems, or test suites. Repository contents: `README.md`, `AGENTS.md`, `123.txt`, `222.txt`.

### Environment (verified)

| Tool | Version | Path |
|------|---------|------|
| Node.js | v22.14.0 | `/exec-daemon/node` (via nvm) |
| Python | 3.12.3 | `/usr/bin/python3` |
| Git | 2.43.0 | `/usr/bin/git` |

No package manager lockfiles (`package-lock.json`, `pnpm-lock.yaml`, `requirements.txt`, etc.) are present.

### Development

There is nothing to install, lint, test, build, or run until application code is added.

**Smoke-test the toolchain** (no repo dependencies required):

```bash
node -e "console.log('Node OK:', process.version)"
python3 -c "print('Python OK')"
git status
```

When code is added to this repository, update this section with:

- How to install dependencies
- How to run lint/test/build
- How to start development servers
- Any non-obvious caveats
