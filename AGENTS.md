# AGENTS.md

## Cursor Cloud specific instructions

This is an empty scaffold repository (`test10`) with no application code, dependencies, build system, or test suite. Current tracked files: `README.md`, `AGENTS.md`, `123.txt`, `222.txt`.

### Environment

Verified on the Cloud Agent VM:

- **Node.js**: v22.14.0 (via nvm)
- **Python**: 3.12.3
- **Git**: 2.43.0

No package manifests exist (`package.json`, `pyproject.toml`, `requirements.txt`, `Makefile`, `docker-compose.yml`, etc.), so there is nothing to install beyond the VM baseline toolchain.

### Development

There are currently no lint, test, build, or dev-server commands for this repository.

When application code is added, update this section with:

- How to install dependencies
- How to run lint/test/build
- How to start development servers
- Any non-obvious caveats

### Smoke test (toolchain only)

Until an application exists, verify the environment with:

```bash
node -e "console.log('Node OK:', process.version)"
python3 -c "import sys; print('Python OK:', sys.version.split()[0])"
git rev-parse --is-inside-work-tree
```
