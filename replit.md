# Overview

LicenseHub is a comprehensive enterprise software license management system. It enables organizations to efficiently track, monitor, and manage software licenses. Key capabilities include automated license expiry notifications, multi-currency cost tracking, client management, and detailed reporting. The system centralizes software procurement, renewal cycles, and compliance tracking, aiming to streamline operations and enhance regulatory adherence.

# Recent Changes

**October 14, 2025** - PHP Backend Integration & Security Improvements:
- ✅ Installed PHP 8.4.10 for native PHP API support in Replit
- ✅ Created PHP development server router (php-server.php) for API endpoint handling
- ✅ Configured PHP server on port 8000 with proper routing to all API endpoints
- ✅ Fixed CORS headers in PHP files to allow all origins (changed from localhost-only)
- ✅ Implemented environment variable approach for database credentials (MYSQL_HOST, MYSQL_DATABASE, MYSQL_USER, MYSQL_PASSWORD)
- ✅ Updated critical PHP files to use secure configuration: api/licenses.php, api/clients.php, api/login.php, api/config/database.php
- ✅ Maintained fallback values for backward compatibility during migration
- ✅ Created SECURITY_IMPORTANT.md documenting security risks and remediation steps
- ✅ Created api/db_config_secure.php as secure configuration reference
- ✅ Verified all API endpoints working: licenses (4 records), clients (3 records), login
- ✅ Frontend successfully integrating with PHP backend via Vite proxy
- ✅ System fully operational end-to-end with PHP + MySQL + React stack

**October 14, 2025** - Fixed CPanel Deployment Configuration:
- ✅ Updated API base URL from `/lms/api` to `/License/api` for cPanel deployment
- ✅ Changed Vite base path from `/LMS/` to `/License/` in vite.config.ts
- ✅ Updated React Router basename from `/lms` to `/License` in src/App.tsx
- ✅ Fixed API URL detection to use `cybaemtech.net/License/api` when deployed
- ✅ Corrected TypeScript errors in server/index.ts (exchange rate API types)
- ✅ Both frontend and backend configured for proper cPanel deployment at https://cybaemtech.net/License/
- ✅ Application running successfully with MySQL database connection

**October 13, 2025** - Fixed Email Notification Time Persistence:
- ✅ Fixed GET /api/notification-settings endpoint to read actual notification_time from database instead of returning hardcoded "09:00"
- ✅ Verified complete persistence: scheduler correctly reads 15:30 (3:30 PM) from database on server restart
- ✅ Email notification time now persists across application restarts with full database support
- ✅ Added proper timezone support (reads from database, defaults to UTC)
- ✅ Confirmed automatic scheduler initialization works correctly on cold starts
- ✅ System properly saves and retrieves user-configured notification times via Settings UI

**October 13, 2025** - Enhanced Email Notification System with History & 7-Day Support:
- ✅ Added full 7-day notification support (backend + frontend + database migration)
- ✅ Implemented Email History view in Settings to track all sent/failed emails
- ✅ Added database migration system to automatically update schema on startup
- ✅ Email history displays notification type, status, timestamps, and recipient details
- ✅ Fixed notification days to include all intervals: 45, 30, 15, 7, 5, 1, 0 days
- ✅ Automatic backfill of legacy notification settings for 7-day column
- ✅ Real-time scheduler restart when admin changes notification time via UI
- ✅ Added collapsible email history panel with status badges and timestamps

**October 13, 2025** - Implemented Automatic Email Configuration UI:
- ✅ Added comprehensive settings UI in NotificationCenter for automatic email configuration
- ✅ Users can now configure notification time directly through the web interface
- ✅ Added notification day selection (30, 15, 7, 1, 0, expired days)
- ✅ Email scheduler automatically restarts when settings are changed via UI
- ✅ Fixed API method mismatch (changed frontend from PUT to POST)
- ✅ Verified automatic email system is fully operational without manual button clicks
- ✅ Created HOW_TO_USE_AUTOMATIC_EMAILS.md guide for users
- ✅ System sends emails automatically at configured time daily
- ✅ No manual intervention required - emails are completely automated

**October 13, 2025** - Implemented SMTP Email Integration:
- ✅ Migrated from basic mail() to PHPMailer SMTP for professional email delivery
- ✅ Created SmtpMailer utility class for centralized email management
- ✅ Configured SMTP settings via environment variables (SMTP_HOST, SMTP_PORT, SMTP_USERNAME, SMTP_PASSWORD, SMTP_FROM_EMAIL, SMTP_FROM_NAME)
- ✅ Updated EmailNotificationService.php to use SMTP with environment credentials
- ✅ Updated notificationmail.php to use SMTP instead of mail() function
- ✅ Automatic CC to admin on all client notifications for real-time tracking
- ✅ Both client and admin receive license expiry emails automatically
- ✅ Note: User dismissed SendGrid integration, using custom SMTP configuration instead

**October 13, 2025** - Completed Replit Import & Fixed Authentication:
- ✅ Successfully installed all npm dependencies (506 packages)
- ✅ Configured MySQL database connection using Replit Secrets
- ✅ Fixed bcrypt password compatibility issue (converted PHP $2y$ hashes to Node.js $2b$ format)
- ✅ Updated admin user passwords to work with Node.js bcrypt
- ✅ Verified database connectivity and API endpoints
- ✅ Both frontend (port 5000) and backend (port 8000) running successfully
- ✅ Login functionality working correctly
- ✅ Application fully operational and ready for development

**October 10, 2025** - Email Notification System Implementation:
- ✅ Integrated ReplitMail for automated email notifications
- ✅ Created professional HTML email templates with urgency-based color coding
- ✅ Implemented automatic daily scheduler (runs at 09:00) to check expiring licenses
- ✅ Added duplicate prevention system using `email_notifications` tracking table
- ✅ Fixed database queries to match actual MySQL schema structure
- ✅ Support for all notification intervals: 45, 30, 15, 5, 1, and 0 days before expiry
- ✅ Email sends to both admin (via ADMIN_EMAIL) and client email addresses
- ✅ Background scheduler service with configurable check times
- ✅ Comprehensive logging of sent/failed emails with timestamps

**October 10, 2025** - Successfully migrated project to Replit environment:
- Installed all npm dependencies (506 packages)
- Configured MySQL database connection using Replit Secrets for secure credential management
- Verified database connectivity to cPanel MySQL server (82.25.105.94)
- Both frontend (port 5000) and backend (port 8000) servers running successfully
- Application fully functional and ready for development

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript.
- **Styling**: Tailwind CSS, supporting dark mode and responsive design.
- **State Management**: React Hooks (useState, useEffect).
- **Routing**: React Router DOM for SPA navigation.
- **Build Tool**: Vite for fast development and optimized builds.
- **Component Structure**: Modular, with reusable components and page-specific layouts.

## Backend Architecture
- **Runtime**: Node.js with Express.js.
- **Database Driver**: `mysql2/promise` for cPanel MySQL.
- **Authentication**: Session-based authentication using bcrypt for password hashing.
- **API Design**: RESTful endpoints with CORS support.
- **Database Connection**: MySQL connection pool with parameterized queries.
- **Email Notifications**: Replit Mail integration for automated expiry notifications.

## Data Storage Solutions
- **Primary Database**: MySQL (cPanel hosted).
- **Connection Management**: Connection pooling with `mysql2/promise`.
- **Key Tables**: `users`, `license_purchases`, `clients`, `currencies`, `email_notifications`, `notification_settings`, `vendors`, `tools`, `license_allocations`.

## Authentication & Authorization
- **Authentication**: Email/password with bcrypt hashing.
- **Session Management**: Basic session handling.
- **Route Protection**: `ensureDb` middleware.
- **User Roles**: Supports Admin, Accounts, and User roles with CRUD permission controls.

## Notification System Architecture
- **Email Provider**: Replit Mail connector API with automatic authentication.
- **Trigger Points**: Configurable days before license expiry (30, 15, 7, 1, 0, expired).
- **Delivery Method**: Rich HTML email notifications with urgency-based color coding and plain text fallback.
- **Email Design**: Professional responsive HTML templates with gradient headers, structured tables, and mobile-friendly layout.
- **Recipients**: Both admin (configurable via `ADMIN_EMAIL` env var) and client email addresses.
- **Automated Scheduler**: Background service that runs daily at user-configured time to check and send notifications automatically.
- **Configuration UI**: Web-based settings interface in NotificationCenter for time and notification day configuration.
- **Dynamic Scheduler**: Automatically restarts with new settings when configuration is changed via UI.
- **Duplicate Prevention**: Database-backed tracking system prevents sending duplicate notifications for the same license/day.
- **Manual Trigger**: API endpoint for on-demand notification checks via NotificationCenter UI (for testing only).
- **Customization**: User-configurable notification schedules (time and days) via NotificationCenter Settings UI.
- **Tracking & Logging**: `email_notifications` table logs all sent/failed emails with timestamps and status.
- **Authentication**: Automatically uses `REPL_IDENTITY` or `WEB_REPL_RENEWAL` environment variables.
- **Zero Manual Work**: Emails are sent automatically - no button clicks required for daily operations.

## UI/UX Decisions
- **Design Template**: Admin dashboard template for consistent UI.
- **Theming**: Dark mode support via Tailwind CSS.
- **Forms**: Multi-step license form for structured data input, direct input fields for clients/vendors, and comprehensive forms for vendor and client details including financial, tax, and contact information.
- **Currency Display**: Prioritizes INR display with real-time conversion for non-INR currencies.

## Technical Implementations
- **Cross-platform Compatibility**: `cross-env` for environment variables, ensuring Windows, macOS, and Linux compatibility.
- **Automated Client/Vendor Creation**: Streamlined license form automatically creates client and vendor records on submission if new.
- **Data Validation**: Robust validation for fields like PAN (e.g., 10-character uppercase enforcement).
- **Database Migration**: Successfully migrated from PostgreSQL to MySQL with updated drivers and queries.

# External Dependencies

## Core Services
- **cPanel MySQL Database**: Primary database storage.
- **MySQL2**: Node.js MySQL client for database interaction.

## Development & Build Tools
- **Vite**: Frontend build tool and development server.
- **TypeScript**: For static type checking.
- **ESLint**: Code linting.
- **Tailwind CSS**: Utility-first CSS framework.
- **Concurrently**: For running multiple development processes.

## Frontend Libraries
- **React Router DOM**: Client-side routing.
- **Recharts**: Data visualization.
- **Lucide React**: Icon library.
- **date-fns**: Date manipulation.

## Backend Dependencies
- **Express.js**: Web application framework.
- **CORS**: Middleware for cross-origin requests.
- **bcrypt**: Password hashing library.

## Email & Notification Infrastructure
- **SMTP Email Service**: PHPMailer with configurable SMTP settings (Gmail, Outlook, custom servers)
- **Email Configuration**: Environment-based SMTP credentials for secure, production-ready email delivery
- **SmtpMailer Utility**: Centralized email service with singleton pattern for consistent delivery
- **Admin Notifications**: Automatic CC to admin on all client emails for real-time tracking
- **Previous Integration Note**: User declined SendGrid connector, using custom SMTP instead