# AGENTS.md

## Cursor Cloud specific instructions

This is a minimal placeholder repository (`test10`) with no application code. Tracked files: `README.md`, `123.txt`, `222.txt`, and this file. There are no applications, services, dependencies, build systems, or test suites.

### Environment

Verified on the Cloud VM (no install step required):

- **Node.js**: v22.14.0 (`/exec-daemon/node`)
- **Python**: 3.12.3 (`/usr/bin/python3`)
- **Git**: 2.43.0

### Services

No services to start. There is no backend, frontend, database, or dev server in this repo.

### Development

| Task | Status |
|------|--------|
| Install dependencies | N/A — no `package.json`, `requirements.txt`, or similar |
| Lint | N/A — not configured |
| Test | N/A — not configured |
| Build | N/A — not configured |
| Dev server | N/A — not configured |

When application code is added, update this section with install, lint/test/build, and dev-server commands.

### Smoke test

To confirm the toolchain can read repo files:

```bash
node -e "console.log(require('fs').readFileSync('README.md','utf8').trim())"
python3 -c "print(open('README.md').read().strip())"
```
