# CRM System

Please find the project on master branch.
A Laravel-based Customer Relationship Management (CRM) web application for managing clients, contacts, prospects, sales opportunities, products, appointments, users, and business documents such as invoices and quotations.

## Overview

This project is a full-stack CRM system built with Laravel. It is designed to help a business organize customer information, track prospects, manage sales opportunities, schedule appointments, maintain product records, and support administrative/commercial users through a structured dashboard.

The application follows Laravel’s MVC architecture and includes backend controllers, Eloquent models, Blade views, database migrations, authentication-related functionality, and frontend assets managed through Vite.

## Main Features

- Client management
- Contact management
- Prospect management
- Sales opportunity management
- Product management
- Appointment / rendez-vous management
- User management
- Authentication and logout
- Password reset and password change workflows
- Admin and commercial dashboards
- Front-office pages for public/client-facing interaction
- Invoice and quotation generation/download
- Soft delete and restore functionality for several entities
- Profile management, including user image/logo updates
- Email sending functionality

## Tech Stack

- **Backend:** Laravel 9, PHP 8
- **Frontend:** Blade, HTML, CSS, JavaScript
- **Styling / UI:** Bootstrap, Sass
- **Database:** MySQL
- **Build Tool:** Vite
- **PDF Generation:** Laravel DomPDF
- **Notifications / UI Feedback:** SweetAlert
- **Version Control:** Git and GitHub

## Project Structure

```text
CrmSystem/
├── app/
│   ├── Http/Controllers/
│   └── Models/
├── database/
│   └── migrations/
├── resources/
│   └── views/
├── routes/
│   └── web.php
├── public/
├── tests/
├── composer.json
├── package.json
└── vite.config.js
