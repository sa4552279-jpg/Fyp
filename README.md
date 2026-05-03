# SIM OTP Service - Laravel Application

A modern Laravel-based OTP service platform that provides virtual phone numbers for receiving SMS verification codes.

## 🚀 Features

- **User Authentication**: Secure login/register with token-based sessions
- **OTP Service**: Purchase virtual numbers and receive SMS codes
- **Payment Integration**: UPI, PayPal, and Cryptocurrency payments
- **Referral System**: Earn commissions by referring users
- **Admin Panel**: Complete management dashboard
- **API Support**: RESTful API for mobile applications
- **Real-time Updates**: Live SMS monitoring and status updates

## 📋 Prerequisites

- PHP 8.2 or higher
- Composer
- MySQL 5.7 or higher
- Node.js & NPM (for frontend assets)

## 🛠️ Installation

### 1. Clone the Repository
```bash
git clone <repository-url>
cd simotp-laravel
```

### 2. Install Dependencies
```bash
composer install
npm install
```

### 3. Environment Configuration
```bash
cp .env.example .env
php artisan key:generate
```

Update your `.env` file with database and service configurations:

```env
# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=simotp_laravel
DB_USERNAME=your_username
DB_PASSWORD=your_password

# PayPal Configuration
PAYPAL_CLIENT_ID=your_paypal_client_id
PAYPAL_CLIENT_SECRET=your_paypal_client_secret
PAYPAL_ENVIRONMENT=sandbox

# UPI Configuration
UPI_MERCHANT_ID=your_merchant_id
UPI_MERCHANT_TOKEN=your_merchant_token
UPI_MIN_RECHARGE=10

# Application Settings
WEBSITE_URL=http://localhost:8000
SUPPORT_URL=https://example.com/support
```

### 4. Database Setup
```bash
php artisan migrate
```

### 5. Seed Initial Data (Optional)
```bash
php artisan db:seed
```

### 6. Start the Application
```bash
php artisan serve
```

Visit `http://localhost:8000` to access the application.

## 🔧 Configuration

### Payment Gateways

#### PayPal Setup
1. Create a PayPal Developer account
2. Create a new application
3. Get your Client ID and Secret
4. Update `.env` file with credentials

#### UPI Setup
1. Register with BharatPe or similar UPI service
2. Get your Merchant ID and Token
3. Update `.env` file with credentials

#### Crypto Setup
1. Choose a crypto payment processor (CoinGate, etc.)
2. Get API credentials
3. Configure webhook URLs

### OTP Service APIs
1. Register with OTP service providers
2. Add API details in Admin Panel
3. Configure servers and services

## 📱 API Usage

### Authentication
```bash
# Login
POST /api/v1/login
{
    "email": "user@example.com",
    "password": "password"
}

# Register
POST /api/v1/register
{
    "name": "John Doe",
    "username": "johndoe",
    "email": "user@example.com",
    "password": "password",
    "refer_code": "optional"
}
```

### OTP Service
```bash
# Get Services
GET /api/v1/service?server=1&token=your_token

# Buy Number
POST /api/v1/buynumber
{
    "server": 1,
    "service": 123,
    "token": "your_token"
}

# Get SMS
GET /api/v1/getMessage?order_id=order123&token=your_token
```

### Payments
```bash
# UPI Recharge
POST /api/v1/upi
{
    "txn_id": "TXN123456789",
    "token": "your_token"
}

# Crypto Address
POST /api/v1/crypto/generate-address
{
    "amount": 100,
    "currency": "BTC",
    "token": "your_token"
}
```

## 🎯 Admin Panel

Access the admin panel at `/admin/dashboard` (admin credentials required).

### Admin Features
- User Management
- Service Configuration
- Transaction Monitoring
- Payment Gateway Setup
- System Settings
- Analytics Dashboard

## 🏗️ Project Structure

```
simotp-laravel/
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── Api/          # API Controllers
│   │   │   ├── AdminController.php
│   │   │   ├── AuthController.php
│   │   │   ├── PaymentController.php
│   │   │   └── ServiceController.php
│   │   └── Middleware/       # Custom Middleware
│   └── Models/               # Eloquent Models
├── database/
│   └── migrations/           # Database Schema
├── routes/
│   ├── api.php              # API Routes
│   └── web.php              # Web Routes
├── resources/
│   └── views/               # Blade Templates
└── config/
    └── paypal.php           # Payment Configurations
```

## 🔐 Security Features

- Token-based authentication
- CSRF protection
- Input validation
- SQL injection prevention
- XSS protection
- Rate limiting
- Admin access control

## 📊 Database Schema

### Key Tables
- `user_data` - User accounts
- `user_wallet` - User balances
- `active_number` - Purchased numbers
- `otp_server` - SMS service providers
- `service` - Available services
- `user_transaction` - Payment history
- `refer_data` - Referral tracking

## 🚀 Deployment

### Production Setup
1. Set `APP_ENV=production`
2. Set `APP_DEBUG=false`
3. Configure production database
4. Set up SSL certificates
5. Configure web server (Nginx/Apache)
6. Set up queue workers
7. Configure caching

### Docker Deployment
```bash
docker-compose up -d
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Email: support@example.com
- Documentation: [Link to docs]
- Issues: [GitHub Issues]

## 🔄 Changelog

### Version 1.0.0
- Initial Laravel conversion
- Complete OTP service functionality
- Payment gateway integration
- Admin panel
- API endpoints
- Referral system

---

**Note**: This is a converted Laravel application from an existing PHP project. All original functionality has been preserved and enhanced with modern Laravel features.
