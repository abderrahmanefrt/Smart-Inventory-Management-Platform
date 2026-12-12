# Smart Inventory Management System

A full-stack inventory management application designed to simplify product management and stock tracking.

The project aims to provide an efficient and scalable solution for managing inventory, organizing products, monitoring stock quantities, and handling inventory operations through a RESTful API.

> **Project Status:** In Development 🚧

## Features

### Product Management
- Create new products.
- Retrieve all products.
- Retrieve a product by ID.
- Update product information.
- Delete products.

### Search & Filtering
- Search products by name.
- Filter products by minimum and maximum price.
- Filter products by available quantity.
- Combine multiple filters in a single request.

### Pagination & Sorting
- Paginated product listings.
- Configurable page size.
- Sort products by name, price, quantity, or creation date.
- Ascending and descending order.

### Data Validation
- Request validation using Zod.
- Positive price validation.
- Non-negative integer quantity validation.
- Input validation and error handling.

## Tech Stack

### Backend
- Node.js
- Express.js
- TypeScript

### Database
- PostgreSQL
- Sequelize ORM

### Validation
- Zod

### Development Tools
- Visual Studio Code
- REST Client (API testing)

## Project Structure

```text
backend/
├── src/
│   ├── config/
│   │   └── database.ts
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── uploads/
│   ├── utils/
│   ├── app.ts
│   └── server.ts
├── requests.http
├── .env
├── package.json
└── tsconfig.json
```

## API Endpoints

### Products

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/products` | Get all products |
| GET | `/api/products/:id` | Get a product by ID |
| POST | `/api/products` | Create a product |
| PUT | `/api/products/:id` | Update a product |
| DELETE | `/api/products/:id` | Delete a product |

### Query Parameters

The products endpoint supports several query parameters:

| Parameter | Description |
|---|---|
| `page` | Page number |
| `limit` | Number of products per page |
| `search` | Search by product name |
| `minPrice` | Minimum product price |
| `maxPrice` | Maximum product price |
| `minQuantity` | Minimum available quantity |
| `maxQuantity` | Maximum available quantity |
| `sortBy` | Field used for sorting |
| `order` | ASC or DESC |

### Example Requests

```http
GET /api/products?page=1&limit=10

GET /api/products?search=samsung

GET /api/products?minPrice=100&maxPrice=500

GET /api/products?minQuantity=10&maxQuantity=50

GET /api/products?sortBy=price&order=ASC

GET /api/products?search=samsung&minPrice=100&sortBy=price&order=DESC
```

## Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- PostgreSQL
- npm

### Installation

1. Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Navigate to the backend directory:

```bash
cd backend
```

3. Install dependencies:

```bash
npm install
```

4. Configure environment variables.

Create a `.env` file in the backend directory:

```env
PORT=3000
DATABASE_URL=postgres://USERNAME:PASSWORD@localhost:5432/smart_inventory
```

Replace the database credentials with your own PostgreSQL configuration.

5. Start the development server:

```bash
npm run dev
```

The API will be available at:

```text
http://localhost:3000
```

## API Testing

API endpoints can be tested using the REST Client extension in Visual Studio Code.

The `requests.http` file contains example HTTP requests for testing product operations, search, filtering, pagination, and sorting.

## Roadmap

- [x] Backend project setup
- [x] PostgreSQL database connection
- [x] Sequelize integration
- [x] Product CRUD operations
- [x] Zod validation
- [x] Product search
- [x] Price and quantity filtering
- [x] Pagination
- [x] Sorting
- [ ] Category management
- [ ] Product-category relationships
- [ ] User authentication and authorization
- [ ] Stock movement tracking
- [ ] Dashboard and inventory statistics
- [ ] Frontend development with React and TypeScript

## Project Goals

This project is being developed to strengthen practical skills in:

- REST API development
- Backend architecture with Express and TypeScript
- Relational database design
- ORM and database management
- Data validation and error handling
- Full-stack application development

## License

This project is currently developed for educational and portfolio purposes.
