# Node Docker

A containerised Node.js blog API that I used to learn Docker for development and production. The API runs behind an Nginx reverse proxy, stores data in MongoDB, and keeps sessions in Redis. Compose files split the dev and prod setups.

## Architecture

```
client ──▶ nginx :80 ──/api──▶ node-app :3000 ──▶ mongo
                                     │
                                     └──▶ redis (sessions)
```

## API

| Method | Path | Auth | Description |
| --- | --- | --- | --- |
| `POST` | `/api/v1/users/signup` | | Create an account (bcrypt-hashed password) |
| `POST` | `/api/v1/users/login` | | Log in and start a Redis-backed session |
| `GET` | `/api/v1/posts` | | List posts |
| `POST` | `/api/v1/posts` | Yes | Create a post |
| `GET` | `/api/v1/posts/:id` | | Get a post |
| `PATCH` | `/api/v1/posts/:id` | Yes | Update a post |
| `DELETE` | `/api/v1/posts/:id` | Yes | Delete a post |

## Running it

**Development** (bind-mounted source, nodemon hot reload, Nginx on port 3000):

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml up -d --build
```

**Production:**

```bash
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
```

Stop and clean up:

```bash
docker compose -f docker-compose.yml -f docker-compose.dev.yml down -v
```

### Configuration

| Variable | Default |
| --- | --- |
| `MONGO_USER`, `MONGO_PASSWORD` | none |
| `MONGO_IP`, `MONGO_PORT` | `mongo`, `27017` |
| `REDIS_URL`, `REDIS_PORT` | `redis`, `6379` |
| `SESSION_SECRET` | set your own |

## What it covers

- A Dockerfile with a build arg that switches between dev and prod installs
- Compose override files for each environment
- Nginx reverse proxy and load balancing (`scale` the `node-app` service)
- Named volumes for Mongo data
- Service discovery by container name

## Tech stack

Node.js · Express · MongoDB / Mongoose · Redis · express-session · Nginx · Docker Compose
