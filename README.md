# masix-backend-pro

Node.js (Express) + MongoDB backend.

## Prerequisites
- Node.js 16+
- MongoDB connection string
- JWT secret
- Email credentials (Gmail App Password recommended) for contact form notifications

## Environment variables
Create a `.env` file based on `.env.example`:

- `MONGO_URI`
- `JWT_SECRET`
- `EMAIL_USER`
- `EMAIL_PASS`
- `PORT` (default: 5000)

## Install
```bash
npm install
```

## Run (production)
```bash
npm start
```

## API
- `POST /api/contact/` - saves a contact message and sends an email
- `POST /api/admin/register`
- `POST /api/admin/login`
- `GET /api/admin/messages` (requires JWT `Authorization` header)

## Deployment notes
- This project uses `server.js` as the entrypoint.
- `npm start` runs `node server.js`.

