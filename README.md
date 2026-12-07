# Ghost Clothing — E-commerce Website

A client e-commerce website developed for **Ghost Clothing**, a streetwear clothing brand. The application provides an online shopping experience and supporting store-management functionality.

> **Portfolio case study:** This repository documents my development contribution with the owner's permission. It does not contain the production application source code.

## Project overview

Ghost Clothing is a PHP and MySQL web application built for a real business. The customer-facing website includes a branded storefront, product shopping, customer account access, cart and checkout functionality, and customer support.

The project involved both customer-facing development and backend integrations needed to support day-to-day e-commerce workflows.

## Screenshots

### Homepage and storefront

![Ghost Clothing homepage](documentation/homepage.png)

*The deployed storefront and main customer entry point.*

### Product catalogue

![Ghost Clothing product catalogue](documentation/product-catalogue.png)

*Product browsing and catalogue presentation.*

### Shopping cart

![Ghost Clothing shopping cart](documentation/shopping-cart.png)

*The cart view before checkout.*

### Admin dashboard

![Ghost Clothing admin dashboard](documentation/admin-dashboard.png)

*The store-management interface. The screenshot is included as portfolio evidence.*

## Key functionality

### Customer experience
- Customer registration and login
- Email verification
- Password-reset code workflow
- Guest checkout
- Shopping cart and checkout
- Customer support chat
- WhatsApp and telephone support fallback

### Store management
- Product administration
- Product size and colour management
- Order workflow support

### Integrations and operations
- PayFast payment integration
- SMTP email delivery, including welcome emails
- Server-side AI API integration for customer support
- Scheduled task configured through a server cron job
- Server configuration and application-hardening work

## Technology

| Technology | Use |
|---|---|
| PHP 8.3 | Server-side application logic |
| MySQL | Relational database |
| HTML | Page structure |
| CSS | Styling and responsive presentation |
| JavaScript | Client-side interactions |
| PayFast | Payment integration |
| SMTP | Email delivery |
| AI API | Customer-support assistance |

## My development contribution

I worked on the implementation of the website, including:
- PHP application logic and database-backed functionality
- Customer registration, login, email verification and password-reset flows
- Guest checkout, cart and checkout functionality
- PayFast integration
- SMTP email delivery
- Product administration for sizes and colours
- Customer-support integration and fallback contact options
- Server-side configuration and operational tasks

This was practical client work involving the development and integration of features for a deployed business website.

## Project evidence

- [x] Homepage and storefront
- [x] Product catalogue
- [x] Shopping cart
- [x] Admin dashboard

Customer-support screenshots are not included; the selected screenshots focus on the storefront, shopping workflow and store-management interface.

## Architecture and implementation notes

The application uses PHP for server-side processing and MySQL for persistent data. External services are integrated server-side where appropriate. Sensitive credentials must be supplied through private server configuration and must never be committed to this repository.

This repository is a **documentation and visual case study**, not a distributable copy of the production application. No production source code, database export or live customer/order data is included.

## Security and privacy

This is a public portfolio repository, so I have only included project information and selected screenshots. The live website's source code, database, customer and order records, and private server settings are not stored here.

No passwords, API keys, email account credentials or PayFast keys are included. The admin screenshot should only be kept public if it does not reveal customer details, private order information or anything else the business would want kept private.

## Project status

The website has been implemented and deployed for the client. This repository records the project, technology, development contribution and selected visual evidence.
