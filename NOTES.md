# Fixes and Changes for Dockerization

## Gemfile
- Added the 'mysql2' gem for connecting to a MySQL database, replacing the 'sqlite3' gem.

## Gemfile.lock
- After adding 'mysql2', the lock file was regenerated to ensure consistent gem versions.

## config/database.yml
- The 'production' environment configuration was updated to use environment variables (`ENV.fetch(...)`) for the database host, user, password, and database name. This is a best practice for Dockerized applications to keep credentials out of the codebase.

## config/initializers/assets.rb
- Corrected a typo from `config.assetss.version` to `config.assets.version` to resolve a `NoMethodError`.

## Dockerfile.base
- Created a base image using `ruby:3.3.8-alpine` to install all system-level dependencies for Ruby gems, including `mariadb-dev` for the `mysql2` gem, `build-base`, `libvips-dev`, etc.

## Dockerfile.app
- Created an application-specific Dockerfile that uses `ruby-3.3.8v1` as its base.
- Configured the container to run in a `RAILS_ENV=production` environment.
- Added a `CMD` to start the Puma server.

## docker-compose.yml
- Defined three services:
    - `app`: The Rails application, built from `Dockerfile.app`. It depends on the `db` service.
    - `db`: A MySQL 8.0 container that uses a named volume for persistent data.
    - `nginx`: An Nginx container to act as a reverse proxy, routing traffic to the `app` service.
- Configured environment variables for all services using a `.env` file for secrets management.
- Added Docker healthchecks for both the `app` and `db` services to ensure they are ready before services that depend on them start.

## nginx.conf
- Created a simple Nginx configuration file to act as a reverse proxy, forwarding requests from port 80 to the Rails app running on port 3000.