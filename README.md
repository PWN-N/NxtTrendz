# NxtTrendz — Full-Stack E-Commerce Platform

NxtTrendz is a full-stack e-commerce web application built with **React.js** and **Django REST Framework**. It provides an integrated shopping experience with user authentication, product discovery, and cart management, supported by RESTful APIs.

The project demonstrates full-stack application development, API integration, containerization, and CI/CD automation.

## Key Features

- **User Authentication:** User registration, login, and JWT-based authentication.
- **Product Management:** Browse products and view individual product details.
- **Product Discovery:** Search, filter, sort, and paginate product listings.
- **Protected Routes:** Restrict access to authenticated application pages.
- **Shopping Cart:** Add products, update quantities, and remove items.
- **REST API Integration:** React frontend communicates with the Django backend through RESTful APIs.

## Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, JavaScript, Vite |
| Backend | Python, Django, Django REST Framework |
| Database | SQLite |
| Authentication | JWT |
| API Communication | REST APIs, Axios |
| Containerization | Docker, Docker Compose |
| CI/CD | Jenkins |
| Development Tools | Linux, Git, GitHub |

## Architecture

The application follows a frontend-backend architecture:

```text
                 NxtTrendz
                     |
          +----------+----------+
          |                     |
     React Frontend        Django Backend
          |                     |
     Axios / REST API <--------> REST Framework
                                |
                            SQLite Database

          Docker Compose
          |             |
      Frontend       Backend

          Jenkins CI/CD
                |
       Build Docker Images
                |
       Push Images to Docker Hub
```

## Project Structure

```text
NxtTrendz/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── context/
│   │   ├── App.jsx
│   │   └── ...
│   ├── Dockerfile
│   └── package.json
│
├── backend/
│   ├── manage.py
│   ├── requirements.txt
│   ├── Dockerfile
│   └── ...
│
├── docker-compose.yml
└── Jenkinsfile
```

## Getting Started

### Prerequisites

Install the following tools:

- Git
- Python 3.12
- Node.js 22 or compatible version
- npm
- Docker and Docker Compose (for containerized execution)

### 1. Clone the Repository

```bash
git clone https://github.com/PWN-N/NxtTrendz.git
cd NxtTrendz
```

### 2. Set Up the Backend

```bash
cd backend

python -m venv venv
source venv/bin/activate

pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

The Django backend runs at:

`http://localhost:8000`

### 3. Set Up the Frontend

Open another terminal:

```bash
cd NxtTrendz/frontend

npm install
npm run dev
```

Start the Vite development server and open the local URL displayed in your terminal.

## Docker Setup

The project includes Dockerfiles for both frontend and backend services, with Docker Compose for running them together.

Create the `.env` file required by the Compose configuration, using the environment settings expected by the backend.

From the project root:

```bash
docker compose up --build
```

To stop the containers:

```bash
docker compose down
```

## CI/CD Pipeline

NxtTrendz uses **Jenkins** to automate the Docker image build and publishing workflow.

The Jenkins pipeline contains three stages:

1. **Checkout:** Retrieves the source code from the GitHub repository.
2. **Build:** Builds separate Docker images for the frontend and backend.
3. **Push:** Authenticates with Docker Hub and publishes the generated images.

The pipeline uses Jenkins credentials with the ID `dockerhub-credentials` for Docker Hub authentication.

## Engineering Highlights

- Designed a full-stack application with a React frontend and Django REST API backend.
- Implemented JWT-based authentication and protected application routes.
- Integrated frontend components with backend APIs for product and cart operations.
- Used Docker and Docker Compose to package and run application services.
- Configured Jenkins CI/CD automation to build and publish Docker images.

## Repository

**GitHub:** [PWN-N/NxtTrendz](https://github.com/PWN-N/NxtTrendz)

---

*Built as a full-stack development project to practice frontend engineering, backend API development, containerization, and CI/CD automation.*
