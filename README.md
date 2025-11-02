# Human Resource Management Portal (HRMS)

A comprehensive Human Resource Management System built with Django, featuring role-based access control, employee management, and a beautiful 3D CSS interface.

## Project Overview

**Development Period:** April–July 2024  
**Team Size:** 5  
**Technologies:** Python, Django, MySQL, HTML5, CSS3

## Features

- **Role-based Employee Management System**
  - Admin, HR Manager, Department Manager, and Employee roles
  - Different access levels based on user role
  
- **Admin Dashboard**
  - Comprehensive CRUD operations for employee management
  - Real-time statistics and analytics
  - Quick actions for common tasks

- **Secure Authentication**
  - Django's built-in authentication system
  - Role-based access control (RBAC)
  - Protected routes and views

- **Responsive UI with 3D CSS Effects**
  - Modern gradient designs
  - Interactive 3D card effects
  - Fully responsive layout for all devices
  - Smooth animations and transitions

## Installation

### Prerequisites

- Python 3.8 or higher
- MySQL Server
- pip (Python package manager)

### Setup Instructions

1. **Clone or navigate to the project directory**

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   ```

3. **Activate the virtual environment**
   - Windows:
     ```bash
     venv\Scripts\activate
     ```
   - Linux/Mac:
     ```bash
     source venv/bin/activate
     ```

4. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

5. **Configure MySQL Database**
   - Create a MySQL database named `hrms_db`
   - Update database credentials in `hrms/settings.py` if needed:
     ```python
     DATABASES = {
         'default': {
             'ENGINE': 'django.db.backends.mysql',
             'NAME': 'hrms_db',
             'USER': 'your_username',
             'PASSWORD': 'your_password',
             'HOST': 'localhost',
             'PORT': '3306',
         }
     }
     ```

6. **Run migrations**
   ```bash
   python manage.py makemigrations
   python manage.py migrate
   ```

7. **Create a superuser**
   ```bash
   python manage.py createsuperuser
   ```

8. **Collect static files**
   ```bash
   python manage.py collectstatic
   ```

9. **Run the development server**
   ```bash
   python manage.py runserver
   ```

10. **Access the application**
    - Open your browser and navigate to: `http://127.0.0.1:8000/`
    - Login with your superuser credentials or create new accounts

## Project Structure

```
project/
├── manage.py
├── requirements.txt
├── README.md
├── hrms/                    # Main project configuration
│   ├── __init__.py
│   ├── settings.py          # Django settings
│   ├── urls.py              # Main URL configuration
│   ├── wsgi.py
│   └── asgi.py
├── employees/               # Employees app
│   ├── __init__.py
│   ├── models.py           # Employee and Department models
│   ├── views.py            # View functions
│   ├── urls.py             # App URL routing
│   ├── forms.py            # Form classes
│   ├── admin.py            # Admin configuration
│   └── apps.py
├── templates/              # HTML templates
│   ├── base.html
│   ├── login.html
│   ├── dashboard.html
│   ├── employee_list.html
│   ├── employee_form.html
│   ├── employee_detail.html
│   ├── employee_delete.html
│   └── profile.html
├── static/                 # Static files
│   ├── css/
│   │   └── style.css       # Main stylesheet with 3D effects
│   └── js/
│       └── main.js         # JavaScript functionality
├── media/                  # User uploaded files
└── staticfiles/           # Collected static files
```

## User Roles

### Administrator
- Full system access
- Can manage all employees
- Can create, update, and delete employees
- Access to all dashboard features

### HR Manager
- Can manage all employees
- Create, update, and delete employee records
- View all employee information
- Access to employee management dashboard

### Department Manager
- Can view employees in their department
- Limited management capabilities
- Access to dashboard and employee list

### Employee
- View own profile
- Update personal information
- Limited access to dashboard

## Key Features Explained

### 3D CSS Effects
The application uses modern CSS 3D transforms and gradients to create an engaging user interface:
- 3D card hover effects
- Gradient backgrounds and buttons
- Smooth animations and transitions
- Interactive elements with transform effects

### Role-Based Access Control
- Views are protected with decorators (`@login_required`, `@user_passes_test`)
- Users can only access features appropriate for their role
- Secure authentication throughout

### CRUD Operations
- **Create:** Add new employees through the employee form
- **Read:** View employee list and details
- **Update:** Edit employee information
- **Delete:** Remove employees from the system

## Usage

1. **Login:** Access the system with your credentials
2. **Dashboard:** View overview statistics and recent employees
3. **Employee Management:** (HR/Admin only)
   - Click "Employees" to view all employees
   - Use search and filters to find specific employees
   - Click "Add New Employee" to create a new record
   - Click on employee rows to view, edit, or delete
4. **Profile:** View and edit your personal information

## Database Models

### Employee (Custom User Model)
- Extends Django's AbstractUser
- Fields: employee_id, phone, role, department, position, salary, hire_date, status, profile_picture, address, bio
- Auto-generates employee ID (EMP-0001, EMP-0002, etc.)

### Department
- Fields: name, description, created_at
- Linked to employees through ForeignKey

## Development Notes

- The project uses Django's custom user model feature
- Static files are collected to `staticfiles/` directory
- Media files (profile pictures) are stored in `media/` directory
- The application is configured for MySQL database

## Security Considerations

- CSRF protection enabled
- Password validation rules applied
- SQL injection protection through Django ORM
- XSS protection through template escaping
- Secure authentication system

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Edge (latest)
- Safari (latest)
- Mobile browsers (responsive design)

## Future Enhancements

- Employee attendance tracking
- Leave management system
- Payroll management
- Performance reviews
- Department-wise analytics
- Export data functionality
- Email notifications

## License

This project was developed as part of a team project (April-July 2024).

## Contact

For questions or support, please contact the development team.

