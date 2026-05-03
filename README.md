# Contacts Book API

A minimal contacts-book service using Node.js, Express, and SQLite.

## Features

- RESTful CRUD API for contacts
- SQLite database with seeded sample entries
- Secure HTTPS using a self-signed `server.pem` certificate
- Automated tests with Vitest and Supertest
- Dockerized deployment with Docker Compose

## Install

```bash
npm install
```

## Run locally

```bash
npm start
```

The API is available at:

```text
https://localhost:3443/contacts
```

The frontend is available at:

```text
https://localhost:3443/
```

## Run tests

```bash
npm test
```

## Frontend

A static frontend is served from `public/` and uses the REST API directly. Open `https://localhost:3443/` in your browser, accept the self-signed certificate warning, and manage contacts from the UI.

## Docker

Build and run the service with Docker Compose:

```bash
docker compose up --build
```

Then open:

```text
https://localhost:3443/contacts
```

## API Endpoints

- `GET /contacts` - list all contacts
- `GET /contacts/:id` - get one contact
- `POST /contacts` - create a new contact
- `PUT /contacts/:id` - update a contact
- `DELETE /contacts/:id` - delete a contact

### Contact payload example

```json
{
  "firstName": "Jane",
  "lastName": "Doe",
  "email": "jane.doe@example.com",
  "phone": "555-0101"
}
```

## Self-signed certificate

The app uses `server.pem`, a single PEM file that contains both the private key and certificate.

To regenerate it manually:

```bash
openssl req -x509 -nodes -newkey rsa:2048 -days 365 -keyout server.pem -out server.pem -subj "/CN=localhost"
```
