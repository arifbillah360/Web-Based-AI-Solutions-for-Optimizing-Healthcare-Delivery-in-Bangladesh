# Next-gen National Health Portal System

A web-based healthcare management system designed to optimize healthcare delivery in Bangladesh. This platform streamlines the appointment booking process, making it easier for patients to access medical services and for healthcare providers to manage their schedules efficiently.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Technology Stack](#technology-stack)
- [Database Structure](#database-structure)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [User Roles](#user-roles)
- [Screenshots](#screenshots)
- [Project Structure](#project-structure)

## Overview

The Next-gen National Health Portal System is a comprehensive web application that facilitates seamless interaction between patients, doctors, and administrators. The system provides an intuitive interface for booking doctor appointments, managing medical schedules, and maintaining patient records.

### Key Objectives

- Simplify the appointment booking process for patients
- Enable efficient schedule management for doctors
- Provide administrators with comprehensive oversight tools
- Improve healthcare accessibility in Bangladesh
- Reduce waiting times and optimize resource allocation

## Features

### For Patients
- **User Registration & Authentication**: Secure account creation and login
- **Doctor Directory**: Browse and search available doctors by specialty
- **Appointment Booking**: Book appointments with preferred doctors based on available schedules
- **Schedule Viewing**: Check doctor availability and session timings
- **Appointment Management**: View, track, and cancel appointments
- **Profile Management**: Update personal information and account settings

### For Doctors
- **Dashboard**: Overview of appointments and schedules
- **Schedule Management**: Create and manage consultation sessions
- **Patient Records**: Access patient information and appointment history
- **Appointment Control**: View and manage booked appointments
- **Profile Settings**: Update professional information and credentials

### For Administrators
- **Complete System Oversight**: Full control over the healthcare portal
- **Doctor Management**: Add, edit, and remove doctor profiles
- **Patient Management**: View and manage patient accounts
- **Schedule Oversight**: Monitor and manage all consultation schedules
- **Appointment Tracking**: View and manage all appointments in the system
- **Specialty Management**: Manage medical specialties and categories

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript
- **Backend**: PHP
- **Database**: MySQL
- **Email Service**: PHPMailer 6.10
- **Dependency Management**: Composer
- **Web Server**: Apache (recommended) or Nginx

## Database Structure

The system uses a MySQL database (`medical`) with the following main tables:

### Core Tables

1. **webuser**: Central user authentication table
   - Stores email and user type (Admin/Doctor/Patient)

2. **admin**: Administrator account details
   - Email and password credentials

3. **doctor**: Doctor profiles and credentials
   - Personal information, contact details
   - Specialty assignments
   - Authentication credentials

4. **patient**: Patient account information
   - Personal details (name, address, DOB)
   - Contact information
   - Medical ID (NIC)
   - Authentication credentials

5. **appointment**: Appointment records
   - Links patients to scheduled sessions
   - Appointment numbers and dates

6. **schedule**: Doctor consultation schedules
   - Session titles and details
   - Date and time information
   - Patient capacity (number of patients)

7. **specialties**: Medical specialties catalog
   - 56+ medical specialties including:
     - Cardiology
     - Pediatrics
     - General Surgery
     - Dermatology
     - And many more...

## Installation

### Prerequisites

- PHP 7.3 or higher
- MySQL 5.7 or higher
- Apache/Nginx web server
- Composer (for dependency management)

### Setup Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/Web-Based-AI-Solutions-for-Optimizing-Healthcare-Delivery-in-Bangladesh.git
   cd Web-Based-AI-Solutions-for-Optimizing-Healthcare-Delivery-in-Bangladesh
   ```

2. **Install dependencies**
   ```bash
   composer install
   ```

3. **Database Setup**
   - Create a MySQL database named `medical`
   - Import the SQL file:
     ```bash
     mysql -u root -p medical < SQL_Database.sql
     ```

4. **Configure database connection**
   - Open `connection.php`
   - Update database credentials:
     ```php
     $servername = "localhost";
     $username = "root";
     $password = "";
     $dbname = "medical";
     ```

5. **Configure web server**
   - Point your web server document root to the project directory
   - Ensure PHP is properly configured
   - Enable necessary PHP extensions (mysqli, etc.)

6. **Set permissions**
   ```bash
   chmod 755 -R .
   chmod 644 connection.php
   ```

## Configuration

### Database Configuration

Edit `connection.php` to match your database settings:

```php
$servername = "localhost";
$username = "your_username";
$password = "your_password";
$dbname = "medical";
```

### Default Credentials

After installing the database, you can login with these default accounts:

**Admin Account:**
- Email: `contact@arifbillah.com`
- Password: `Green2025@!`

**Doctor Account:**
- Email: `doctor@edoc.com`
- Password: `123`

**Patient Account:**
- Email: `patient@edoc.com`
- Password: `123`

**Important:** Change these default passwords immediately after first login in a production environment.

### Timezone Configuration

The system is configured for Asia/Kolkata timezone. To change:
- Edit `login.php` line 28
- Update to your preferred timezone

## Usage

### Getting Started

1. **Access the application**
   - Navigate to `http://localhost/` (or your configured domain)

2. **For New Patients**
   - Click "REGISTER" on the homepage
   - Fill in the registration form with required details
   - Login with your new credentials

3. **Booking an Appointment**
   - Login as a patient
   - Browse available doctors or search by specialty
   - Select a doctor and view their schedule
   - Choose an available time slot
   - Confirm your appointment

### Administrator Workflow

1. Login with admin credentials
2. Add new doctors with their specialties
3. Monitor system activities
4. Manage schedules and appointments
5. View reports and statistics

### Doctor Workflow

1. Login with doctor credentials
2. Create consultation sessions/schedules
3. View upcoming appointments
4. Access patient information
5. Manage availability

## User Roles

### 1. Administrator (User Type: 'a')
- Full system access
- User management capabilities
- System configuration control

### 2. Doctor (User Type: 'd')
- Schedule management
- Appointment viewing
- Patient record access
- Profile management

### 3. Patient (User Type: 'p')
- Appointment booking
- Doctor browsing
- Personal profile management
- Appointment history viewing

## Screenshots

The `Screenshots` folder contains visual documentation of the system:
- Homepage interface
- Login and registration pages
- Patient dashboard
- Doctor dashboard
- Admin panel
- Appointment booking process
- Schedule management interface

## Project Structure

```
.
├── admin/                      # Administrator panel
│   ├── index.php              # Admin dashboard
│   ├── doctors.php            # Doctor management
│   ├── patient.php            # Patient management
│   ├── schedule.php           # Schedule oversight
│   ├── appointment.php        # Appointment management
│   └── ...
├── doctor/                     # Doctor portal
│   ├── index.php              # Doctor dashboard
│   ├── schedule.php           # Schedule management
│   ├── appointment.php        # Appointment viewing
│   ├── patient.php            # Patient records
│   └── ...
├── patient/                    # Patient portal
│   ├── index.php              # Patient dashboard
│   ├── booking.php            # Appointment booking
│   ├── doctors.php            # Doctor directory
│   ├── schedule.php           # Schedule viewing
│   └── ...
├── css/                        # Stylesheets
│   ├── main.css               # Main styles
│   ├── animations.css         # Animation effects
│   ├── admin.css              # Admin panel styles
│   └── ...
├── img/                        # Images and icons
├── PHPMailer/                  # Email functionality
├── vendor/                     # Composer dependencies
├── Screenshots/                # Application screenshots
├── connection.php              # Database connection
├── index.php                   # Landing page
├── login.php                   # User authentication
├── signup.php                  # User registration
├── logout.php                  # Session termination
├── SQL_Database.sql            # Database schema
├── composer.json               # Dependency configuration
└── README.md                   # This file
```

## Security Considerations

While this is a functional healthcare management system, please consider the following for production deployment:

1. **Password Security**: Implement proper password hashing (bcrypt/Argon2)
2. **SQL Injection**: Use prepared statements for all database queries
3. **Session Security**: Implement secure session management
4. **HTTPS**: Use SSL/TLS certificates for encrypted communication
5. **Input Validation**: Validate and sanitize all user inputs
6. **Access Control**: Implement role-based access control (RBAC)
7. **Data Privacy**: Comply with healthcare data protection regulations (HIPAA, GDPR, etc.)

## Future Enhancements

Potential improvements for the system:

- Integration with AI-based diagnostic tools
- Telemedicine/video consultation features
- Electronic Medical Records (EMR) integration
- Mobile application development
- SMS/Email appointment reminders
- Multi-language support (Bengali localization)
- Payment gateway integration
- Medical report upload and storage
- Prescription management system
- Analytics and reporting dashboard

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is developed for optimizing healthcare delivery in Bangladesh. Please ensure compliance with local healthcare regulations and data protection laws when deploying this system.

## Support

For issues, questions, or contributions, please open an issue in the repository.

## Acknowledgments

- Built with PHP and MySQL
- Uses PHPMailer for email functionality
- Designed to address healthcare accessibility challenges in Bangladesh
- Inter font family for typography

---

**Note**: This system is designed for educational and development purposes. Ensure proper security measures, data encryption, and compliance with healthcare regulations before deploying in a production environment.
