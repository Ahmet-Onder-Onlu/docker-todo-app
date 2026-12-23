# Docker Workshop: To-Do App

A completed version of Docker's official workshop. It containerises a Node.js to-do application and runs it with MySQL through Docker Compose.

The application code comes from Docker's [getting-started-app](https://github.com/docker/getting-started-app). This repository contains my work through the [Docker workshop](https://docs.docker.com/get-started/workshop/): the `Dockerfile`, the Compose configuration and the MySQL setup.

## Topics covered

- Building an image and using layer caching
- Bind mounts for development with automatic reload
- Named volumes for persistent data
- Communication between containers
- Defining a multi-container application with Docker Compose

## Running

```bash
docker compose up -d
```

Open http://localhost:3000. Stop the application with `docker compose down`.

To build and run only the application image, which uses SQLite by default:

```bash
docker build -t todo-app .
docker run -p 3000:3000 todo-app
```

## API

| Method | Path | Action |
|---|---|---|
| `GET` | `/items` | List items |
| `POST` | `/items` | Add an item |
| `PUT` | `/items/:id` | Update an item |
| `DELETE` | `/items/:id` | Delete an item |

Run the tests with `yarn install && yarn test`.

## License

[MIT](LICENSE)
