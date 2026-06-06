# AGENTS.md

## Cursor Cloud specific instructions

This is currently an empty placeholder repository (`test10`). It contains only `README.md`, `AGENTS.md`, and two trivial text files (`123.txt`, `222.txt`). There are no applications, services, dependencies, build systems, or test suites.

### Environment

Verified toolchain in Cloud Agent VMs:

- **Node.js**: v22.14.0 (via nvm; npm 10.9.7)
- **Python**: 3.12.3
- **Git**: 2.43.0

No dependency installation is required. The VM update script is a no-op (`true`) until a package manager lockfile or requirements file is added.

### Services

| Service | Required? | Notes |
|---------|-----------|-------|
| *(none)* | No | No backend, frontend, database, or orchestration config exists |

### Development

There is nothing to lint, test, build, or run yet. When application code is added, update this section with:

- How to install dependencies
- How to run lint/test/build
- How to start development servers
- Any non-obvious caveats
