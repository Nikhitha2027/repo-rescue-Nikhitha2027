# Campus Notice Board

A simple Node.js HTTP API that lets students view campus club notices and check the app's health status.

**Tech stack:** Node.js (18 or later), built-in `http` module and Node's built-in test runner. No external dependencies.

For product details, see the [PRD](docs/PRD.md).

## Prerequisites

- Node.js 18 or later
- Git

## Setup

```bash
git clone https://github.com/Nikhitha2027/repo-rescue-Nikhitha2027.git
cd repo-rescue-Nikhitha2027
npm install
cp .env.example .env
```

On Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp`.

## Run

```bash
npm start
```

The app runs at http://localhost:3000. Check it works by opening http://localhost:3000/health.

## Test

```bash
npm test
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /notices | Returns all campus club notices |
| GET | /health | Returns the application health status |

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| PORT | Port used by the HTTP server | 3000 |

Real values live in your local `.env`, which is never committed. Use `.env.example` as the template.

## Project Structure

```
.github/pull_request_template.md
docs/PRD.md, PROBLEM_STATEMENT.md
src/server.js
tests/notices.test.js
.env.example
.gitignore
package.json
README.md
```

## License

MIT