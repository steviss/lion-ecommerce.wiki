# eCommerce App Architecture Documentation

## 1. Introduction
This document outlines the architecture and key components of the full-stack **Next.js** eCommerce application. The application integrates multiple services, including **Sanity.io** for content management, **PostgreSQL** for transactional data, **Firebase** for authentication, and **AWS Amplify** for deployment.

## 2. Architecture Diagram
The following **Mermaid** diagram represents the overall architecture:

```mermaid
graph TD;
    A[Next.js (Frontend & API Routes)] -->|Fetches Content| B[Sanity.io (Headless CMS)];
    A -->|Handles Sales, Users, Pricing| C[PostgreSQL (AWS Aurora)];
    A -->|ORM for DB Operations| D[Prisma];
    A -->|Authentication| E[Firebase Auth];
    A -->|Hosting & Deployment| F[AWS Amplify];

    subgraph "Data Storage"
        B[Sanity.io (CMS)]
        C[PostgreSQL (AWS Aurora)]
    end

    subgraph "Cloud Infrastructure"
        F[AWS Amplify (Hosting & Deployment)]
    end
```

## 3. Fullstack Next.js Application
### **Frontend**
- Built with **Next.js** for both UI rendering and API routes.
- **Features:**
  - Product listing
  - Checkout flow
  - Blog and articles display
  
### **Backend (API Routes in Next.js)**
- Handles **user authentication**, **sales transactions**, and **pricing data management**.
- Uses **Prisma ORM** to interact with **PostgreSQL**.

### **Authentication**
- **Firebase Auth** is used to handle user sign-ins and identity verification.
- Token validation is performed via middleware in Next.js API routes.

## 4. Database (PostgreSQL + Prisma)
- **PostgreSQL (AWS Aurora)** stores:
  - User information
  - Orders and transactions
  - Product pricing details
- **Prisma ORM** manages database operations and migrations.

## 5. Content Management (Sanity.io)
- **Sanity.io** is used as the **CMS** for blog articles and sales-related content.
- Next.js fetches structured content dynamically via API calls.

## 6. Authentication (Firebase)
- Firebase Auth provides **JWT tokens**.
- API routes validate user authentication before processing any sensitive data.
- Role-based access control (RBAC) can be implemented for admin users.

## 7. Deployment & Infrastructure
- **AWS Amplify** is used for hosting and deploying the Next.js application.
- **Terraform** is used for infrastructure provisioning, including:
  - AWS Amplify configuration
  - PostgreSQL (AWS Aurora) setup
  - Sanity.io CMS integration

## 8. CI/CD Strategy
- **GitHub Actions** automates build and deployment steps.
- Prisma migrations are run automatically before deployment.
- Automated tests ensure stability before each release.

## 9. Conclusion
This documentation provides an overview of the technical choices and structure of the eCommerce application. The architecture ensures **scalability, maintainability, and performance** using modern cloud services and best practices.

