# Central Access Repository

**ALWAYS follow these instructions first and fallback to additional search and context gathering only if the information in the instructions is incomplete or found to be in error.**

The central-access repository is currently in an early development phase with minimal codebase structure. This document provides comprehensive guidance for working with the repository as it grows.

## Current Repository State

**IMPORTANT**: This repository currently contains only a basic README.md file. There are no build systems, dependencies, test suites, or application code to run yet.

## Working Effectively

### Initial Repository Setup
Since the repository is minimal, most standard build/test commands are not applicable yet. When working with this repository:

- Always check the current repository state first: `ls -la` and `find . -type f ! -path "./.git/*"`
- The repository structure will evolve as development progresses

### When Build Systems Are Added
Future development will likely include common build patterns. Be prepared to validate these commands when they become available:

#### Common Build Commands (TO BE VALIDATED WHEN IMPLEMENTED)
- `npm install` -- NEVER CANCEL: May take 5-15 minutes for large projects. Set timeout to 30+ minutes.
- `npm run build` -- NEVER CANCEL: Build processes can take 30-60 minutes. Set timeout to 90+ minutes.
- `pip install -r requirements.txt` -- NEVER CANCEL: Python dependencies may take 10-30 minutes. Set timeout to 45+ minutes.
- `make` or `make build` -- NEVER CANCEL: C/C++ builds can take 45+ minutes. Set timeout to 90+ minutes.

#### Common Test Commands (TO BE VALIDATED WHEN IMPLEMENTED)
- `npm test` -- NEVER CANCEL: Test suites may take 15-30 minutes. Set timeout to 45+ minutes.
- `pytest` -- NEVER CANCEL: Python tests may take 10-20 minutes. Set timeout to 30+ minutes.
- `make test` -- NEVER CANCEL: Compiled language tests may take 20-45 minutes. Set timeout to 60+ minutes.

### Critical Build and Test Guidelines

**NEVER CANCEL LONG-RUNNING COMMANDS**:
- Builds may take 45+ minutes - this is NORMAL
- Test suites may take 15-30+ minutes - this is NORMAL
- Always set timeouts of 60+ minutes for build commands
- Always set timeouts of 30+ minutes for test commands
- If a command appears to hang, wait at least 60 minutes before considering alternatives
- Document actual timing when commands are implemented and tested

### Validation Requirements

When the repository develops application code:

#### Manual Validation Scenarios
- **Web Applications**: Always test complete user workflows, not just startup/shutdown
- **CLI Tools**: Test `--help` commands and process sample files to verify output
- **APIs**: Test complete request/response cycles with actual data
- **Libraries**: Run example usage scenarios and verify expected outputs

#### Pre-Commit Validation
Always run these commands before committing (when they exist):
- Linting: `npm run lint`, `flake8`, `eslint`, etc.
- Formatting: `npm run format`, `black .`, `prettier`, etc.
- Type checking: `tsc --noEmit`, `mypy`, etc.

## Repository Structure Guidance

### Expected Development Patterns
As the repository grows, watch for these common patterns:

#### Frontend Development
- Look for `package.json`, `webpack.config.js`, `vite.config.js`
- Common commands: `npm run dev`, `npm run start`, `npm run serve`
- Build outputs typically in `dist/`, `build/`, or `public/`

#### Backend Development
- Look for `requirements.txt`, `Pipfile`, `package.json` with server scripts
- Common commands: `npm run server`, `python app.py`, `flask run`
- Configuration files: `.env`, `config.json`, `settings.py`

#### Infrastructure/DevOps
- Look for `Dockerfile`, `docker-compose.yml`, `terraform/` directories
- Commands: `docker build`, `docker-compose up`, `terraform plan`

#### Documentation
- Always update documentation when making changes
- Look for `docs/` directories, `README.md` updates needed
- API documentation in `openapi.yml`, `swagger.json`

## Common Tasks and Shortcuts

### Repository Exploration
```bash
# Quick repository overview
ls -la
find . -name "*.json" -o -name "*.py" -o -name "*.js" -o -name "*.ts" -o -name "*.md" | head -20
git --no-pager log --oneline -10

# Find configuration files
find . -name "package.json" -o -name "requirements.txt" -o -name "Dockerfile" -o -name "*.yml" -o -name "*.yaml"

# Find build scripts
find . -name "build.sh" -o -name "setup.py" -o -name "Makefile" -o -name "configure"
```

### Git Workflow
```bash
# Check status and current changes
git --no-pager status
git --no-pager diff

# Commit workflow (when ready)
git add .
git commit -m "descriptive message"
git push
```

## Technology-Specific Guidance

### Node.js Projects
When `package.json` exists:
- Run `npm install` first -- NEVER CANCEL: Set timeout to 30+ minutes
- Check `package.json` scripts section for available commands
- Common dev command: `npm run dev` or `npm start`
- Build command: `npm run build` -- NEVER CANCEL: Set timeout to 60+ minutes
- Test command: `npm test` -- NEVER CANCEL: Set timeout to 30+ minutes

### Python Projects
When `requirements.txt` or `Pipfile` exists:
- Create virtual environment: `python -m venv venv && source venv/bin/activate`
- Install dependencies: `pip install -r requirements.txt` -- NEVER CANCEL: Set timeout to 45+ minutes
- Look for `setup.py`, `pyproject.toml` for project configuration
- Common run commands: `python app.py`, `flask run`, `django runserver`

### Containerized Applications
When `Dockerfile` exists:
- Build: `docker build -t central-access .` -- NEVER CANCEL: Set timeout to 60+ minutes
- Run: `docker run -p 3000:3000 central-access`
- With docker-compose: `docker-compose up` -- NEVER CANCEL: Set timeout to 30+ minutes

## Troubleshooting Common Issues

### Build Failures
1. Check for missing dependencies or configuration files
2. Verify environment variables are set correctly
3. Ensure correct versions of tools (Node.js, Python, etc.)
4. Review error logs thoroughly before making changes

### Test Failures
1. Run tests in isolation to identify specific failures
2. Check for environment setup issues
3. Verify test data and fixtures are available
4. Review recent code changes that might affect tests

### Performance Issues
1. Monitor build times and document them for future reference
2. If builds take longer than expected, document the actual time
3. Look for optimization opportunities in build scripts
4. Consider parallel execution where available

## Future Development Guidelines

As the repository grows:

1. **Always validate new build commands** before documenting them
2. **Time every command** and update timeout recommendations
3. **Test complete user scenarios** for any application functionality
4. **Document workarounds** for any commands that fail in the environment
5. **Update these instructions** when new tools or patterns are introduced

## Emergency Procedures

### When Commands Fail
1. Document the failure in detail
2. Try alternative approaches (different package managers, build tools)
3. Check for environment-specific issues
4. Update instructions to reflect what actually works

### When Builds Take Too Long
1. **NEVER CANCEL** - wait for completion
2. Document actual time taken
3. Update timeout recommendations
4. Look for optimization opportunities for future builds

Remember: These instructions should evolve with the repository. Always validate that instructions work before relying on them, and update them when you discover better approaches.