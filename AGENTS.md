# Agent Instructions

This repository is a Docker-first PHP CLI project.

- Never rely on host-installed PHP, Composer, or PHP extensions.
- Always use the project scripts first:
  - `./bin/php`
  - `./bin/composer`
  - `./bin/up`
  - `./bin/down`
- Prefer Docker Compose workflows for all PHP and Composer tasks.
- Avoid introducing web servers, databases, Xdebug, queues, caches, or other services unless the repository requirements explicitly need them.
- Keep PHP version selection centralized through `.env` and the Compose build argument. Do not hardcode the project PHP version in several places.
- The default target is PHP 8.2 unless the repository configuration says otherwise.
- When changing the Docker workflow, scripts, PHP versioning, or developer commands, update `README.md` and `docs/usage.md` in the same change.
- Keep the environment lean, CLI-oriented, and pleasant for macOS and Linux users.
