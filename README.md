# 💰 Budget Planner — Full-Stack DevOps Project

> A secure, containerized full-stack Budget Planner application with CI/CD automation — built to manage monthly budgets and track expenses end to end.

[![GitHub](https://img.shields.io/badge/GitHub-jiviteshh-181717?style=for-the-badge&logo=github)](https://github.com/jiviteshh)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/naragam-jivitesh-71a4b8313)
[![Built With Spring Boot](https://img.shields.io/badge/Built%20With-Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)](https://spring.io/)
[![React](https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Docker](https://img.shields.io/badge/Containerized-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

---

## 📌 Overview

**Budget Planner** is a production-ready full-stack web application that lets users manage their monthly budgets and track expenses — secured with JWT authentication and fully containerized with Docker. The project features a complete GitHub Actions CI/CD pipeline that automatically builds and pushes Docker images to Docker Hub on every push.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🔐 **JWT Authentication** | Secure login & registration with BCrypt password hashing and stateless auth |
| 💼 **Budget Management** | Create, update, and delete monthly budgets with total spend tracking |
| 🧾 **Expense Tracking** | Add and delete expenses with category, amount, description, and date |
| 👤 **User Isolation** | Every user sees only their own budgets and expenses |
| 🐳 **Dockerized** | Both frontend and backend fully containerized and hosted on Docker Hub |
| ⚙️ **CI/CD Pipeline** | GitHub Actions automatically builds and pushes Docker images on every commit |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React (Vite), Axios, Context API |
| Backend | Spring Boot 3, Java 21, Spring Security + JWT |
| Database | MySQL, Spring Data JPA (Hibernate) |
| Containerization | Docker, Docker Hub |
| CI/CD | GitHub Actions |

---

## 🏗️ Architecture

```
User → React Frontend → Spring Boot Backend → MySQL
                ↓
        Docker Containers
                ↓
        GitHub Actions CI/CD
                ↓
        Docker Hub (Image Registry)
```

---

## ⚙️ GitHub Actions CI/CD

On every push to `main`, the pipeline automatically:

1. Builds the Spring Boot backend JAR
2. Builds the React frontend production assets
3. Builds Docker images for both
4. Pushes images to Docker Hub

Workflow files are located under `.github/workflows/`

---

## 🚀 Getting Started

### Prerequisites

- Java `21+`
- Node.js `18+`
- Docker
- MySQL

### Run with Docker

```bash
# Clone the repository
git clone https://github.com/jiviteshh/budget-planner.git
cd budget-planner

# Pull and run backend
docker pull jiviteshh/budget-backend:latest
docker run -p 8080:8080 jiviteshh/budget-backend:latest

# Pull and run frontend
docker pull jiviteshh/budget-frontend:latest
docker run -p 5173:5173 jiviteshh/budget-frontend:latest
```

### Run Locally (without Docker)

```bash
# Backend
cd BudgetPlannerr
./mvnw spring-boot:run

# Frontend
cd budget-frontend
npm install
npm run dev
```

### Environment Variables (Backend)

```env
SPRING_DATASOURCE_URL=jdbc:mysql://localhost:3306/budgetdb
SPRING_DATASOURCE_USERNAME=your_username
SPRING_DATASOURCE_PASSWORD=your_password
JWT_SECRET=your_jwt_secret
```

---

## 📡 API Endpoints

### Auth

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/auth/register` | Register a new user |
| POST | `/api/auth/login` | Login and receive JWT token |

### Budgets

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/budgets` | Get all budgets for current user |
| POST | `/api/budgets` | Create a new budget |
| PUT | `/api/budgets/{id}` | Update a budget |
| DELETE | `/api/budgets/{id}` | Delete a budget |

### Expenses

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/expenses` | Get all expenses for current user |
| POST | `/api/expenses` | Add a new expense |
| DELETE | `/api/expenses/{id}` | Delete an expense |

---

## 🗺️ Roadmap

- [ ] Expense analytics and monthly charts
- [ ] Budget limit alerts
- [ ] Export reports as PDF
- [ ] Frontend deployment on Vercel/Netlify

---

## 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Jivitesh**
Built to explore the full DevOps workflow — from writing code to containerizing and automating deployments end to end. 🚀

- GitHub: [@jiviteshh](https://github.com/jiviteshh)
- LinkedIn: [linkedin.com/in/naragam-jivitesh-71a4b8313](https://www.linkedin.com/in/naragam-jivitesh-71a4b8313)

---

> ⭐ If this project helped you understand full-stack DevOps, please give it a star!
