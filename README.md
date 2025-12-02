# FastAPI Template with UV Package Manager

A modern, production-ready FastAPI template using UV package manager for fast dependency management and Python 3.13.

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [Development](#development)
- [Docker Deployment](#docker-deployment)
- [Project Structure](#project-structure)
- [API Documentation](#api-documentation)
- [Testing](#testing)
- [Contributing](#contributing)
- [License](#license)
- [Contact](#contact)

## Overview

This is a production-ready FastAPI template designed for rapid development and deployment. It leverages UV, an extremely fast Python package manager written in Rust, to provide lightning-fast dependency installation and management.

### Key Technologies

- **FastAPI**: Modern, fast web framework for building APIs
- **UV**: Extremely fast Python package manager
- **Uvicorn**: Lightning-fast ASGI server
- **Loguru**: Simplified logging with beautiful console output
- **Supabase**: Backend-as-a-Service integration
- **Docker**: Containerization for consistent deployment
- **Python 3.13**: Latest Python features and performance improvements

## System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[HTTP Client]
        B[Web Browser]
    end

    subgraph "API Layer"
        C[FastAPI Application]
        D[CORS Middleware]
        E[Router Layer]
    end

    subgraph "Service Layer"
        F[API Routes]
        G[Business Logic]
        H[Logging Service]
    end

    subgraph "Data Layer"
        I[Supabase]
        J[External APIs]
    end

    subgraph "Infrastructure"
        K[Docker Container]
        L[Uvicorn Server]
        M[Log Files]
    end

    A --> D
    B --> D
    D --> C
    C --> E
    E --> F
    F --> G
    G --> H
    G --> I
    G --> J
    H --> M
    C --> L
    L --> K

    style C fill:#00a67e
    style L fill:#47a047
    style K fill:#2496ed
    style I fill:#3fcf8e
```

### Request Flow

```mermaid
sequenceDiagram
    participant Client
    participant CORS
    participant FastAPI
    participant Router
    participant Schema
    participant Service
    participant Logger

    Client->>CORS: HTTP Request
    CORS->>FastAPI: Validate Origin
    FastAPI->>Router: Route Request
    Router->>Schema: Validate Input
    Schema->>Service: Process Business Logic
    Service->>Logger: Log Activity
    Logger-->>Service: Continue
    Service-->>Router: Return Response
    Router-->>FastAPI: Format Response
    FastAPI-->>CORS: Add CORS Headers
    CORS-->>Client: HTTP Response
```

### Application Structure

```mermaid
graph LR
    subgraph "Project Root"
        A[src/]
        B[tests/]
        C[Docker]
        D[Config Files]
    end

    subgraph "src/"
        E[main.py]
        F[app/]
        G[services/]
        H[schemas/]
        I[models/]
    end

    subgraph "app/"
        J[app.py]
        K[routers/]
    end

    subgraph "services/"
        L[logs/]
    end

    A --> E
    A --> F
    A --> G
    A --> H
    A --> I
    F --> J
    F --> K
    G --> L

    style A fill:#ffd700
    style F fill:#87ceeb
    style G fill:#98fb98
    style H fill:#dda0dd
```

## Features

- **Fast Development**: UV package manager provides extremely fast dependency installation
- **Modern Python**: Built on Python 3.13 with latest language features
- **Auto Documentation**: Interactive API docs with Swagger UI and ReDoc
- **CORS Support**: Pre-configured CORS middleware for cross-origin requests
- **Structured Logging**: Beautiful console logs with Loguru and file rotation
- **Docker Ready**: Multi-stage Docker build for optimized production images
- **Type Safety**: Full Pydantic validation for request/response models
- **Hot Reload**: Development server with automatic reload on code changes
- **Production Ready**: Optimized for deployment with best practices

## Prerequisites

Before you begin, ensure you have the following installed:

- **Python 3.13+**: [Download Python](https://www.python.org/downloads/)
- **UV Package Manager**: Install with:
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```
- **Docker** (optional): [Download Docker](https://www.docker.com/get-started)
- **Git**: [Download Git](https://git-scm.com/downloads)

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd fastapi_template_uv
```

### 2. Install Dependencies

Using UV (recommended):

```bash
# Create virtual environment and install dependencies
uv sync

# Activate virtual environment
source .venv/bin/activate  # On Linux/macOS
# or
.venv\Scripts\activate     # On Windows
```

Using pip (alternative):

```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -e .
```

### 3. Environment Configuration

Create a `.env` file in the project root (if needed for your setup):

```bash
# Example environment variables
SUPABASE_URL=your_supabase_url
SUPABASE_KEY=your_supabase_key
LOG_LEVEL=INFO
```

## Running the Application

### Development Mode

Run with hot reload enabled:

```bash
# Using Python directly
python src/main.py

# Or using uvicorn directly
uvicorn src.main:app --reload --host 0.0.0.0 --port 8080
```

The application will be available at:
- **API**: http://localhost:8080
- **Interactive Docs**: http://localhost:8080/docs
- **Alternative Docs**: http://localhost:8080/redoc

### Production Mode

```bash
uvicorn src.main:app --host 0.0.0.0 --port 8080 --workers 4
```

## Development

### Project Structure

```
fastapi_template_uv/
├── src/
│   ├── __init__.py
│   ├── main.py                 # Application entry point
│   ├── app/
│   │   ├── __init__.py
│   │   ├── app.py              # FastAPI app configuration
│   │   └── routers/
│   │       ├── __init__.py
│   │       └── api/
│   │           └── hello_world.py  # Example API endpoint
│   ├── schemas/
│   │   ├── __init__.py
│   │   └── api/
│   │       ├── __init__.py
│   │       └── hi.py           # Pydantic models for validation
│   ├── services/
│   │   ├── __init__.py
│   │   └── logs/
│   │       ├── __init__.py
│   │       └── handlers.py     # Custom logging handlers
│   └── models/
│       └── __init__.py
├── tests/                      # Test files
├── Dockerfile                  # Multi-stage Docker build
├── docker-compose.yml          # Docker Compose configuration
├── pyproject.toml              # Project metadata and dependencies
├── uv.lock                     # Lock file for reproducible builds
├── ruff.toml                   # Linter configuration
├── .pre-commit-config.yaml     # Pre-commit hooks
└── README.md                   # This file
```

### Adding New Endpoints

1. Create a new router in `src/app/routers/api/`:

```python
from fastapi import APIRouter

router = APIRouter()

@router.get("/my-endpoint")
async def my_endpoint():
    return {"message": "Hello!"}
```

2. Register the router in `src/app/routers/__init__.py`

3. The endpoint will automatically appear in the API documentation

### Code Quality

This project uses:
- **Ruff**: Fast Python linter and formatter
- **Pre-commit hooks**: Automated code quality checks

Run linting:

```bash
# Check code
ruff check .

# Format code
ruff format .
```

## Docker Deployment

### Building the Image

```bash
# Build the Docker image
docker build -t fastapi-template-uv:latest .
```

### Running with Docker

```bash
# Run the container
docker run -p 8080:8080 fastapi-template-uv:latest
```

### Using Docker Compose

```bash
# Start the application
docker-compose up -d

# View logs
docker-compose logs -f

# Stop the application
docker-compose down
```

### Multi-Stage Build

The Dockerfile uses a multi-stage build for optimization:

1. **Builder Stage**: Installs dependencies using UV
2. **Runtime Stage**: Creates minimal image with only runtime dependencies

This results in:
- Smaller image size
- Faster deployment
- Better security (fewer tools in production)

## API Documentation

### Available Endpoints

#### Root Endpoint
- **GET** `/` - Redirects to API documentation

#### Hello World API
- **POST** `/hi` - Returns a personalized greeting

**Request Body:**
```json
{
  "name": "Ivan"
}
```

**Response:**
```json
{
  "greeting": "Hello, Ivan!"
}
```

### Interactive Documentation

FastAPI automatically generates interactive documentation:

- **Swagger UI**: http://localhost:8080/docs
  - Try out API endpoints directly
  - View request/response schemas
  - See example values

- **ReDoc**: http://localhost:8080/redoc
  - Alternative documentation interface
  - Better for reading and printing

## Testing

```bash
# Run tests
pytest

# Run with coverage
pytest --cov=src --cov-report=html

# View coverage report
open htmlcov/index.html
```

## Logging

The application uses Loguru for structured logging:

- **Console Output**: Colorized logs with timestamps
- **File Output**: Rotating log files (weekly rotation)
- **Custom Levels**: Includes REQUEST level for HTTP access logs

Logs are saved to `log.log` in the project root.

## Configuration

### pyproject.toml

Contains project metadata, dependencies, and configuration. See [pyproject.toml](pyproject.toml) for details.

### Environment Variables

- `LOG_LEVEL`: Set logging level (DEBUG, INFO, WARNING, ERROR)
- `SUPABASE_URL`: Your Supabase project URL
- `SUPABASE_KEY`: Your Supabase API key

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.

## Contact

**Victor Tong**

- Email: victor@budgetapp.works
- Project Link: [https://github.com/your-username/fastapi_template_uv](https://github.com/your-username/fastapi_template_uv)

---

**Built with FastAPI and UV** - Fast development, faster deployment.
