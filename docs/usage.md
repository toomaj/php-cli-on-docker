# Usage Guide

## Overview

This project runs PHP as a Docker-first CLI environment. The local repository is bind-mounted into the container at `/app`, and the container working directory is also `/app`.

Use the scripts in `bin/` for day-to-day work. They keep PHP and Composer inside Docker, pass arguments through naturally, and map the container process to your local UID/GID where practical so generated files are not owned by root.

## Prerequisites

Install:

- Docker Desktop on macOS, or Docker Engine on Linux
- Docker Compose v2, available as `docker compose`
- Bash

You do not need host PHP or host Composer.

## First-Time Setup

From the repository root, run:

```bash
./bin/up
```

If `.env` does not exist, this copies `.env.example` to `.env`. The default is:

```dotenv
PHP_VERSION=8.2
COMPOSE_PROJECT_NAME=php-cli-workbench
```

Then verify PHP:

```bash
./bin/php -v
```

## Bringing the Environment Up

Run:

```bash
./bin/up
```

This checks that Docker is installed and reachable, ensures `.env` exists, exports your local UID/GID for Compose, and builds the `php` service image.

This is a CLI-only project. There are no web, database, queue, cache, or worker services to keep running.

The built image includes the selected PHP version in its name. With the defaults, the image is:

```text
php-cli-8.2:latest
```

## Bringing the Environment Down

Run:

```bash
./bin/down
```

This runs Docker Compose cleanup with orphan removal:

```bash
docker compose down --remove-orphans
```

It does not delete source code, `.env`, Docker images, or Docker volumes.

## Running PHP

Use:

```bash
./bin/php -v
```

Run a script in the repository:

```bash
./bin/php script.php
```

List loaded PHP modules:

```bash
./bin/php -m
```

Open interactive PHP:

```bash
./bin/php -a
```

All arguments after `./bin/php` are passed to PHP inside Docker:

```bash
./bin/php -d memory_limit=512M script.php --flag value
```

## Running Composer

Use:

```bash
./bin/composer --version
```

Install dependencies:

```bash
./bin/composer install
```

Update dependencies:

```bash
./bin/composer update
```

Require a package:

```bash
./bin/composer require vendor/package
```

All arguments after `./bin/composer` are passed to Composer inside Docker:

```bash
./bin/composer require vendor/package:^1.0 --dev
```

Composer uses `/tmp/composer` as its home inside the container so it can run as your mapped user without writing root-owned files into the repository.

## Local File Mounting

Compose bind-mounts the repository into the container:

```yaml
volumes:
  - ./:/app
```

The container working directory is `/app`. Files you edit locally appear immediately in the container, and files created by PHP or Composer appear immediately on the host.

The local checkout is the source of truth. Do not copy application code into the image for day-to-day development.

## File Ownership

The scripts export:

```bash
HOST_UID="$(id -u)"
HOST_GID="$(id -g)"
```

Compose uses those values for the `php` service:

```yaml
user: "${HOST_UID:-1000}:${HOST_GID:-1000}"
```

This helps PHP and Composer create files owned by your local user on macOS and Linux. If you run `docker compose` directly instead of the project scripts, set `HOST_UID` and `HOST_GID` yourself or expect Compose to use the fallback `1000:1000`.

## Switching PHP Versions

Edit `.env`:

```dotenv
PHP_VERSION=8.3
```

Then rebuild:

```bash
./bin/down
./bin/up
./bin/php -v
```

That builds a version-named image such as:

```text
php-cli-8.3:latest
```

Supported versions are whatever official PHP CLI tags exist for the selected major/minor line, such as:

```dotenv
PHP_VERSION=8.1
PHP_VERSION=8.2
PHP_VERSION=8.3
PHP_VERSION=8.4
```

The Dockerfile uses:

```dockerfile
ARG PHP_VERSION=8.2
FROM php:${PHP_VERSION}-cli
```

Compose passes the `.env` value as a build argument. Keep this as the single source of truth for the project PHP version.

You can keep multiple PHP runtime images locally by repeating the rebuild for each version:

```bash
# Build PHP 8.2
sed -i.bak 's/^PHP_VERSION=.*/PHP_VERSION=8.2/' .env
./bin/up

# Build PHP 8.3
sed -i.bak 's/^PHP_VERSION=.*/PHP_VERSION=8.3/' .env
./bin/up
```

Only the version currently set in `.env` is used by `./bin/php` and `./bin/composer`. To run different versions side by side at the same time, use separate checkouts or a different `COMPOSE_PROJECT_NAME` for each active environment.

## Troubleshooting

### Docker Is Not Running

If you see a Docker reachability error, start Docker Desktop or the Docker daemon, then run:

```bash
./bin/up
```

### Permission Issues

Use the project wrappers instead of calling Compose directly:

```bash
./bin/php -v
./bin/composer install
```

If files were already created as root, fix them from the host with your normal system ownership tools, then rerun the command through the wrapper.

### Container Rebuild Needed After Config Changes

If you change `.env`, `Dockerfile`, or `compose.yaml`, rebuild:

```bash
./bin/down
./bin/up
```

### Wrong PHP Version Still Appearing

Check `.env`:

```bash
grep '^PHP_VERSION=' .env
```

Rebuild the image:

```bash
./bin/down
./bin/up
./bin/php -v
```

If the version is still wrong, force a no-cache rebuild:

```bash
HOST_UID="$(id -u)" HOST_GID="$(id -g)" docker compose build --no-cache php
./bin/php -v
```

## FAQ

### Do I need PHP installed on my host?

No. Use `./bin/php`.

### Do I need Composer installed on my host?

No. Use `./bin/composer`.

### Where does the code live inside the container?

At `/app`.

### Is this a web server setup?

No. This is a PHP CLI setup only.

### Can I add services later?

Yes, but only add services when the project actually needs them. Keep the default environment lean.

### How do I run arbitrary PHP or Composer arguments?

Put them after the wrapper:

```bash
./bin/php -d display_errors=1 script.php --name=value
./bin/composer require vendor/package --dev
```
