# Campus Notice Board

A simple Node.js HTTP API that allows students to view campus club notices and check the application's health status.

## Project Overview

The Campus Notice Board provides a central place for students to access announcements from different campus clubs.

For more details, see [Product Requirements Document](docs/PRD.md).

## Prerequisites

- Node.js installed on your system.
- Git installed on your system.

## Project Setup

1. Clone the repository:

   git clone <repository-url>

2. Navigate to the project directory:

   cd repo-rescue-Nikhitha2027

3. (Optional) Create a local `.env` file using `.env.example` as a reference.

## Running the Application

Start the server:

    npm start

The application runs at:

    http://localhost:3000

The default port is 3000. You can configure a different port using the PORT environment variable.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /notices | Returns all campus club notices |
| GET | /health | Returns the application health status |

## Running Tests

Run the test suite using:

    npm test

The tests use Node.js's built-in test runner.

## Project Structure

    .
    +-- .github/
    ¦   +-- pull_request_template.md
    +-- docs/
    ¦   +-- PRD.md
    ¦   +-- PROBLEM_STATEMENT.md
    +-- src/
    ¦   +-- server.js
    +-- tests/
    ¦   +-- notices.test.js
    +-- .env.example
    +-- .gitignore
    +-- package.json
    +-- README.md

## Environment Variables

The application supports the following environment variable:

| Variable | Description | Default |
|----------|-------------|---------|
| PORT | Port used by the HTTP server | 3000 |

Never commit your actual `.env` file or expose sensitive credentials.

## License

MIT
