# Docker Build and HTTP Smoke Test

## Overview

This assessment implements a GitHub Actions CI workflow for the Example Voting App. The workflow automatically builds the Vote application's Docker image and performs an HTTP smoke test whenever a pull request targets the `main` branch.

## CI Workflow

Workflow file: `.github/workflows/docker-smoke-test.yml`

The workflow performs the following steps:

1. Checks out the pull request code.
2. Builds the Vote application using `vote/Dockerfile` and the `vote/` build context.
3. Starts a container from the newly built image.
4. Repeatedly checks the application endpoint (`/`) until it returns HTTP 200 or the timeout is reached.
5. Captures container logs if the smoke test fails.
6. Removes the test container during cleanup.

## Validation

- Local Docker image build: Successful.
- Local container startup: Successful.
- Local HTTP smoke test: HTTP 200 OK.
- GitHub Actions workflow: Successful.
- GitHub-hosted runner: `ubuntu-24.04`.

## Pull Request

[Add Docker Build and HTTP Smoke Test GitHub Actions Workflow](https://github.com/codesproject/example-voting-app/pull/1)

## Baseline

The assessment branch was created from commit:

`63e9150ca17af4ed05880d4245e486481f73fcb4`