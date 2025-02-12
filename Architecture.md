graph TD;
    A[NextJS (Frontend & API Routes)] -->|Fetches Content| B[Sanity.io (Headless CMS)];
    A -->|Handles Sales, Users, Pricing| C[PostgreSQL (AWS Aurora)];
    A -->|ORM for DB Operations| D[Prisma];
    A -->|Authentication| E[Firebase Auth];
    A -->|Hosting & Deployment| F[AWS Amplify];

    subgraph Data Storage
        B
        C
    end

    subgraph Cloud Infrastructure
        F
    end