# E-Business Website

This project is an e-business website that allows users to register, log in, search for products, view product details, and make purchases. The application is built with a Next.js frontend, a Python/FastAPI backend, and uses Docker for containerization.

## Features

- **User Authentication**: Users can create an account, log in, and log out. Authentication is handled via email and password.
- **Product Catalog**: Users can browse and search for products.
- **Product Details**: Users can view detailed information about each product.
- **Shopping Cart**: Users can add products to a shopping cart.
- **Secure Checkout**: Users can securely complete their purchases using Stripe.

## Technical Stack

- **Frontend**: Next.js, React, TypeScript
- **Backend**: Python, FastAPI, SQLAlchemy
- **Database**: PostgreSQL (production), SQLite (testing)
- **API Specification**: OpenAPI 3.0
- **Containerization**: Docker, Docker Compose

## Project Structure

```
├── backend/
│   ├── src/
│   └── tests/
├── frontend/
│   ├── src/
│   └── tests/
├── specs/
│   └── 001-e-business-website/
│       ├── contracts/
│       ├── data-model.md
│       ├── plan.md
│       ├── quickstart.md
│       ├── research.md
│       ├── spec.md
│       └── tasks.md
└── README.md
```

## Quickstart

### Prerequisites

- Docker
- Docker Compose

### Setup

1.  **Clone the repository**

    ```bash
    git clone <repository-url>
    cd <repository-name>
    ```

2.  **Build and run the services**

    ```bash
    docker-compose up --build
    ```

3.  **Access the application**

    -   **Frontend**: `http://localhost:3000`
    -   **Backend API**: `http://localhost:8000/docs`