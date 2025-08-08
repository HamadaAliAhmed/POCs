# Notification Service

A .NET Core notification service built using Clean Architecture principles that handles multiple types of notifications including SMS, Queue push, and REST API push.

## Architecture

This project follows Clean Architecture principles with the following layers:

- **Domain**: Contains entities, value objects, and domain logic
- **Application**: Contains use cases, interfaces, and application services
- **Infrastructure**: Contains external service implementations (RabbitMQ, HTTP clients, etc.)
- **API**: Contains the Web API controllers and configuration

## Features

- **Queue Processing**: Listens to RabbitMQ queue for incoming notification requests
- **Multiple Notification Types**:
  - SMS notifications
  - Queue push notifications
  - REST API push notifications
- **Clean Architecture**: Separation of concerns with proper dependency management
- **Dependency Injection**: Proper IoC container configuration
- **Async/Await**: Full async support for better performance

## Project Structure

```
src/
├── NotificationService.Domain/          # Domain layer (entities, interfaces)
├── NotificationService.Application/     # Application layer (use cases, services)
├── NotificationService.Infrastructure/  # Infrastructure layer (external services)
└── NotificationService.API/            # Presentation layer (Web API)
```

## Getting Started

### Prerequisites

- .NET 9.0 SDK
- RabbitMQ server
- Visual Studio 2022 or VS Code

### Installation

1. Clone the repository
2. Navigate to the project directory
3. Restore NuGet packages:
   ```bash
   dotnet restore
   ```
4. Build the solution:
   ```bash
   dotnet build
   ```
5. Run the API:
   ```bash
   dotnet run --project src/NotificationService.API
   ```

## Configuration

The service requires the following configuration in `appsettings.json`:

```json
{
  "RabbitMQ": {
    "HostName": "localhost",
    "UserName": "guest",
    "Password": "guest",
    "QueueName": "notifications"
  },
  "SmsSettings": {
    "Provider": "Twilio",
    "AccountSid": "your_account_sid",
    "AuthToken": "your_auth_token"
  },
  "RestApiSettings": {
    "BaseUrl": "https://api.example.com",
    "Timeout": 30
  }
}
```

## Usage

### Sending Notifications

The service listens to a RabbitMQ queue for notification requests. Messages should be in the following format:

```json
{
  "Type": "SMS|QUEUE|REST_API",
  "Recipient": "phone_number_or_endpoint",
  "Message": "Notification message",
  "Subject": "Optional subject for email/REST API",
  "Metadata": {
    "additional": "data"
  }
}
```

### API Endpoints

- `GET /health` - Health check endpoint
- `POST /api/notifications` - Send notification directly via API

## Development

### Adding New Notification Types

1. Create a new notification type in the Domain layer
2. Implement the notification handler in the Application layer
3. Add the infrastructure implementation
4. Register the service in the DI container

### Testing

Run the tests using:
```bash
dotnet test
```

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## License

This project is licensed under the MIT License.
