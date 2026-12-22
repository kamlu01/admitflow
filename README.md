@'
# AdmitFlow

## Requirements
Java 21, Node.js, Git, Docker Desktop

## Run the database
docker compose up -d

## Run the backend (http://localhost:8081)
cd backend
.\mvnw spring-boot:run

## Run the frontend (http://localhost:5173)
Open a second terminal:
cd frontend
npm install
npm run dev
'@ | Set-Content README.md