# PHP on Docker

This repository is a Docker-first PHP CLI project. PHP and Composer run inside Docker Compose, with the local repository bind-mounted into the container at `/app`.

The default PHP version is `8.2`. Change it in `.env` when you need to rebuild against another supported PHP CLI image such as `8.1`, `8.3`, or `8.4`.

## Quick Start

```bash
./bin/up
./bin/php -v
./bin/composer --version
```

`./bin/up` creates `.env` from `.env.example` when needed, builds the PHP image, and prints the active PHP version.

## Common Commands

```bash
./bin/php -v
./bin/php -m
./bin/php script.php
./bin/composer install
./bin/composer update
./bin/composer require vendor/package
./bin/down
```

## PHP Version

The version is selected with one variable:

```dotenv
PHP_VERSION=8.2
```

To switch versions, edit `.env`, then rebuild:

```bash
./bin/down
./bin/up
./bin/php -v
```

The Dockerfile receives `PHP_VERSION` as a build argument and uses the official `php:${PHP_VERSION}-cli` base image.

Built images include the PHP version in the name. For example, PHP 8.2 builds:

```text
php-cli-8.2:latest
```

You can build and keep multiple versioned images locally by changing `PHP_VERSION` and running `./bin/up` for each version. The active runtime for this checkout is still selected by the current `.env`.

## Codex Usage

Codex should use the project scripts instead of host PHP or host Composer:

```bash
./bin/php
./bin/composer
./bin/up
./bin/down
```

Keep PHP version selection centralized in `.env` and avoid adding services unless the project actually needs them.

For the full day-to-day workflow, see [docs/usage.md](docs/usage.md).
