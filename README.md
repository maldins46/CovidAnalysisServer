# CovidAnalysis Server Component

[![CI](https://github.com/maldins46/CovidAnalysisServer/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/maldins46/CovidAnalysisServer/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/maldins46/CovidAnalysisServer)](LICENSE)
![Top language](https://img.shields.io/github/languages/top/maldins46/CovidAnalysisServer)

> **Archived project.** It is frozen at its original stack (Node.js 14/15, Express 4.16, Mongoose 5) and dependencies are intentionally not updated. The server is no longer deployed.

The backend of [CovidAnalysis](https://github.com/maldins46/CovidAnalysis), built with Express and Node.js. It handled push notifications, so that the client could be told when new data was ready, following the [Web Push API](https://developer.mozilla.org/en-US/docs/Web/API/Push_API). It ran on Heroku, deployed from the `main` branch, with a MongoDB Atlas database.

## Technologies

- **Server:** Node.js, Express, web-push
- **Database:** MongoDB, through Mongoose
- **Testing:** Jest, Supertest, mongodb-memory-server

## Endpoints

- `GET /publickey`: returns the public VAPID key used to subscribe.
- `POST /subscribe`: registers a [PushSubscription](https://developer.mozilla.org/en-US/docs/Web/API/PushSubscription) sent in the body.
- `DELETE /unsubscribe`: removes the subscription with the `endpoint` sent in the body.
- `GET /trigger/covid`, `GET /trigger/vaccines`: send a notification about new data to all subscribers. Any other value sends a generic one. Protected with basic authentication.

## Run and test

Set these environment variables, for example in a `.env` file in the project root:

- `PUBLIC_KEY`, `PRIVATE_KEY`: a VAPID key pair, which you can create with `npx web-push generate-vapid-keys`.
- `TRIGGERS_USERNAME`, `TRIGGERS_PASSWORD`: credentials for the trigger endpoints.
- `ENV`: `production` to use the database at `MONGO_URL`; any other value uses an in-memory database.
- `MONGO_URL`: connection string of a MongoDB instance.
- `CLIENT_URL`, `SERVER_URL` (in production) or `CLIENT_DEV_URL`, `SERVER_DEV_URL` (otherwise): the client origin allowed by CORS, and the server address used for notification icons.

Then:

```bash
npm ci
npm start
npm test
```

The in-memory database downloads an old MongoDB binary, which may not run on recent systems. CI uses Node 14 on Debian bullseye with `MONGOMS_VERSION=4.4.29`.

## License

[MIT](LICENSE)
