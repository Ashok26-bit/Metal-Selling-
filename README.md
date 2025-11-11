# Metals Investment Platform

A comprehensive web application for investing and saving in a variety of rare, precious, and industrial metals. This platform goes beyond traditional gold and silver investments, offering access to metals like Indium, Scandium, Rhenium, Osmium, Iridium, Ruthenium, Copper, Bronze, and more.

## Features

- **Clean, Modern UI**: Glass-finish background with olive green theme, blended with pastel colors
- **Customer-Centric UX**: Simple navigation, easy onboarding, and instant KYC
- **Metal Marketplace**: Real-time price listings and daily price charts for each supported metal
- **CRUD Admin**: Full management capabilities for metal products, including price and stock control
- **Buy/Sell Operations**: Safe and instant transactions with digital confirmations
- **Portfolio Tracking**: Monitor owned metals, daily value, and total returns
- **Price Alerts**: Notifications for price changes based on user preferences
- **Monthly Reports**: Downloadable reports for purchases, sales, and price movements
- **QR Code Payments**: Quick payment options using QR codes for UPI/Bank transactions
- **Security**: Bank-grade security measures and best practices for transaction safety
- **Auto-Invest**: SIP feature for periodic investments
- **User Support**: 24/7 chat and support system
- **Localization**: Support for English and Tamil languages

## Tech Stack

### Backend
- **Spring Boot 3.3.3** with Java 21
- **PostgreSQL** for data persistence
- **JWT** for authentication
- **Flyway** for database migrations
- **Spring Security** for security
- **OpenAPI/Swagger** for API documentation

### Frontend
- **React 18** with TypeScript
- **Vite** for build tooling
- **Tailwind CSS** for styling with glassmorphic design
- **React Query** for data fetching and caching
- **React Router** for navigation
- **i18next** for internationalization
- **Recharts** for price charts
- **QRCode.react** for QR code generation

## Getting Started

### Prerequisites
- Java 21+
- Node.js 20+
- Docker and Docker Compose (optional)
- PostgreSQL 16+ (if not using Docker)

### Backend Setup

1. Navigate to the backend directory:
```bash
cd backend
```

2. Configure database in `src/main/resources/application.yml` or use environment variables:
```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/metalsdb
    username: metal_user
    password: metal_pass
```

3. Build and run:
```bash
mvn clean install
mvn spring-boot:run
```

The backend will start on `http://localhost:8080`

### Frontend Setup

1. Navigate to the frontend directory:
```bash
cd frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file (optional):
```env
VITE_API_BASE_URL=http://localhost:8080/api/v1
```

4. Run the development server:
```bash
npm run dev
```

The frontend will start on `http://localhost:5173`

### Docker Setup

1. Build and start all services:
```bash
docker-compose up -d
```

2. Access the application:
- Frontend: http://localhost:5173
- Backend API: http://localhost:8080
- API Documentation: http://localhost:8080/swagger-ui.html

## API Documentation

Once the backend is running, you can access the Swagger UI at:
- http://localhost:8080/swagger-ui.html

## Project Structure

```
.
├── backend/                 # Spring Boot backend
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/       # Java source code
│   │   │   └── resources/  # Configuration and migrations
│   │   └── test/           # Test files
│   └── pom.xml
├── frontend/               # React frontend
│   ├── src/
│   │   ├── api/           # API client code
│   │   ├── components/    # React components
│   │   ├── pages/         # Page components
│   │   ├── i18n/          # Internationalization
│   │   └── main.tsx       # Entry point
│   └── package.json
├── docker-compose.yml      # Docker Compose configuration
└── README.md
```

## Security

- JWT-based authentication
- Password encryption using BCrypt
- Role-based access control (Admin, User, Support)
- Input validation and sanitization
- CORS configuration
- HTTPS support (configure in production)

## Environment Variables

### Backend
- `SPRING_DATASOURCE_URL`: Database connection URL
- `SPRING_DATASOURCE_USERNAME`: Database username
- `SPRING_DATASOURCE_PASSWORD`: Database password
- `APP_JWT_SECRET`: JWT secret key (change in production)
- `APP_PRICING_USE_MOCK`: Use mock pricing data (true/false)
- `APP_PRICING_PROVIDER_BASE_URL`: External pricing API URL
- `APP_PRICING_API_KEY`: Pricing API key

### Frontend
- `VITE_API_BASE_URL`: Backend API base URL

## Testing

### Backend Tests
```bash
cd backend
mvn test
```

### Frontend Tests
```bash
cd frontend
npm test
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support, please open an issue in the repository or contact the development team.


