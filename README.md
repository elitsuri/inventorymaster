# InventoryMaster

> Warehouse and inventory management SaaS with barcode scanning

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
React, FastAPI, Stripe, PostgreSQL

## 🏗️ Architecture
Backend service with React, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/inventorymaster
cd inventorymaster

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
