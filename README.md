# DevConnect 🚀.

Full Stack DevOps Project using:
- React (Frontend)
- Node.js (Backend)
- MongoDB (Database)
- Docker
- Kubernetes
- AWS EC2

## Features
- User Authentication (JWT)
- Create & View Posts

## Run Locally

Prerequisites: Node.js, npm, and a running MongoDB instance reachable by the backend. Check the MongoDB connection configuration in `backend/server.js` before starting.

### Backend
```bash
cd backend
npm install
npm start
```

The Express server listens on port `5000` and mounts the authentication and posts APIs at `/api/auth` and `/api/posts`.

### Frontend
In a separate terminal, starting from the repository root:

```bash
cd frontend
npm install
npm start
```

The frontend uses React Scripts. To create a production frontend build, run `npm run build` from `frontend/`.

## Docker
docker-compose up

## Kubernetes
kubectl apply -f k8s

## Author
Your Name