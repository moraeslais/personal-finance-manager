# Personal Finance Manager

A fullstack application to track personal income and expenses, automatically categorize transactions, and visualize spending patterns over time.

This project focuses on building a realistic finance system, similar to a real production system, with attention to architecture, data consistency, and maintainability.

---

## Features

- User authentication with JWT
- Income and expense management
- Automatic transaction categorization
- CSV bank statement import
- Spending dashboard with charts
- Monthly and category-based analysis
- User-driven categorization improvements
- Dockerized local environment

---

## Automatic Categorization

The categorization logic is intentionally simple at first and designed to evolve.

### Rule-Based Categorization

Transactions are categorized based on:
- Normalized text matching (description)
- Keywords and regex patterns
- A scoring system per category

Examples:
- `"uber", "99", "taxi"` → Transportation  
- `"ifood", "restaurant", "burger"` → Food  
- `"rent", "condo"` → Housing  

If no category reaches a minimum confidence score, the transaction remains **Uncategorized**.

### User Feedback

When a user manually changes a transaction category, this correction is saved and reused for future transactions with similar descriptions. This helps improve accuracy over time without introducing unnecessary complexity.

### Planned Improvement

- Machine Learning-based classifier (Naive Bayes)
- Hybrid approach combining rules and ML
- User-specific training data

---

## Architecture

The application is organized in modules to keep responsibilities clear and make the codebase easier to scale and maintain.

### Backend

- REST API
- Modular structure (controllers, services, repositories)
- Stateless authentication
- Cache layer for frequently accessed data

### Frontend

- Component-based structure
- Strong typing with TypeScript
- Responsive layout
- Data visualization focused on readability

---

## Tech Stack

### Backend
- Node.js
- TypeScript
- NestJS
- PostgreSQL
- Prisma
- Redis
- JWT
- Docker

### Frontend
- React
- TypeScript
- Vite / Next.js
- Tailwind CSS
- Recharts

### Tooling
- Jest
- GitHub Actions
- ESLint
- Prettier
- Swagger

---

## Dashboard

The dashboard focuses on helping users understand their spending behavior over time and provides:
- Expenses by category
- Monthly spending evolution
- Recurring expenses
- Month-over-month comparison
- Basic spending alerts

---

## Testing

- Unit tests for core business logic
- Integration tests for main API endpoints
- Focus on edge cases related to financial data

---

## Running Locally

### Requirements
- Docker
- Docker Compose

### Setup

```bash
git clone https://github.com/moraeslais/personal-finance-manager.git
cd personal-finance-manager
docker-compose up
```
### Local Development
- Backend: http://localhost:3000
- API docs: http://localhost:3000/api

### CSV Import
The application supports importing transactions from CSV files.  
Data from different banks is normalized into a common transaction format before categorization.

### Security Notes
- Password hashing with bcrypt
- Refresh token rotation
- Input validation and sanitization
- Rate limiting (planned)

### Roadmap
- Machine learning-based categorization
- Budget limits and spending alerts
- Recurring transaction detection
- Multi-currency support
- PWA support
- Open Banking integration

### Motivation
This project was built to practice and demonstrate:
- Fullstack development with real-world constraints
- Clean architecture and code organization
- Practical trade-offs in feature design
- Incremental system evolution
