# Gym-CRM System

Welcome to the Gym-CRM Wiki! This documentation provides an overview of the Gym-CRM system, its architecture, setup instructions, and usage guidelines.

## Overview

Gym-CRM is a Customer Relationship Management (CRM) system specifically designed for gym and fitness centers. It leverages a microservices architecture to ensure scalability, reliability, and maintainability.

## Microservices Architecture

The system is composed of the following microservices:

### ApiGateway
- **Function**: Serves as the entry point for all client requests.
- **Technology**: Spring Cloud Gateway

### Eureka Server
- **Function**: Service discovery server.
- **Technology**: Spring Cloud Netflix Eureka

### Core Microservice
- **Function**: Manages core functionalities.
- **Database**: PostgreSQL

### TrainerReportMicroservice
- **Function**: Handles trainer reports.
- **Database**: MongoDB

## Tools and Technologies

- **Zipkin**: Distributed tracing system.
- **RabbitMQ**: Message broker for asynchronous communication.
- **PostgreSQL**: Database for CoreMicroservice.
- **MongoDB**: Database for TrainerReportMicroservice.
- **Spring Boot**: Framework for building microservices.
  - **Spring Cloud**: For building robust and scalable cloud applications.
  - **Spring Security**: For securing the application.
  - **Spring Data**: For data access abstraction.
- **Resilience4j**: CircuitBreaker pattern for fault tolerance.

## Best Practices

- **OWASP Top 10**: Adheres to security best practices.
- **Microservices Patterns**: Implements patterns like CircuitBreaker for resilience.

## Installation

To set up the Gym-CRM system, follow these steps:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/m-nurbek/Gym-CRM.git
   cd Gym-CRM
   ```

2. **Set up the databases**:
   - Install and configure PostgreSQL for CoreMicroservice.
   - Install and configure MongoDB for TrainerReportMicroservice.

3. **Start RabbitMQ**:
   Ensure RabbitMQ is installed and running.

4. **Configure Zipkin**:
   Start Zipkin server for distributed tracing.

5. **Build and run the microservices**:
   Use Maven to build and run each microservice.
   ```bash
   mvn clean install
   mvn spring-boot:run
   ```

## Usage

### Swagger UI
You can access Swagger UI to explore and test the API endpoints at:
[http://localhost:8080/swagger-ui/index.html](http://localhost:8080/swagger-ui/index.html)

## Contributing

We welcome contributions to enhance the Gym-CRM system. Please follow these guidelines:

1. Fork the repository.
2. Create a new branch (`git checkout -b feature/your-feature`).
3. Make your changes and commit them (`git commit -m 'Add some feature'`).
4. Push to the branch (`git push origin feature/your-feature`).
5. Open a Pull Request.

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/m-nurbek/Gym-CRM/blob/main/LICENSE) file for more details.

## Contact

For any inquiries or support, please contact [m-nurbek](https://github.com/m-nurbek).

---

Feel free to copy this content to the new wiki page on your GitHub repository. If you need any changes or additional information, let me know!