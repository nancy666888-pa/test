# TalentScout - Recruitment & Assessment Platform

A full-stack recruitment and skill assessment platform built with Next.js, Prisma, and PostgreSQL.

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Database**: PostgreSQL with Prisma ORM
- **Styling**: Tailwind CSS
- **Authentication**: NextAuth.js

## Database Schema (3NF)

The database is designed following Third Normal Form (3NF) principles:

- **User**: Stores recruiters, candidates, and admins
- **JobPosition**: Represents job openings
- **Application**: Links candidates to jobs
- **Assessment**: Skill tests linked to jobs
- **Question**: Individual test questions (MCQ, Coding, Essay)
- **QuestionOption**: Options for multiple choice questions
- **AssessmentAttempt**: Candidate's test execution
- **Answer**: Candidate's responses

## Getting Started

### Prerequisites

- Node.js 18+
- PostgreSQL 14+

### Database Setup (PostgreSQL)

#### macOS (Homebrew)

1. Install PostgreSQL:
```bash
brew install postgresql@14
brew services start postgresql@14
```

2. Create database user and database:
```bash
# 创建用户和数据库
psql -d postgres -c "CREATE USER \"user\" WITH PASSWORD 'password' CREATEDB;"
psql -d postgres -c "CREATE DATABASE talentscout OWNER \"user\";"

# 授予权限
psql -d talentscout -c "GRANT ALL ON SCHEMA public TO \"user\";"
psql -d talentscout -c "GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO \"user\";"
psql -d talentscout -c "GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO \"user\";"
```

#### Windows / Linux

1. Install PostgreSQL from [official website](https://www.postgresql.org/download/)

2. Open psql or pgAdmin and run:
```sql
CREATE USER "user" WITH PASSWORD 'password' CREATEDB;
CREATE DATABASE talentscout OWNER "user";
GRANT ALL ON SCHEMA public TO "user";
```

> **Note**: If you prefer using a different username/password, update the `DATABASE_URL` in your `.env` file accordingly.

### Installation

1. Install dependencies:
```bash
npm install
```

2. Create `.env` file:
```bash
cp .env.example .env
```

3. Configure your database URL in `.env`:
```
DATABASE_URL="postgresql://user:password@localhost:5432/talentscout"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="your-secret-key-here"
```

4. Sync database schema:
```bash
npx prisma db push
```

5. Generate Prisma client:
```bash
npm run db:generate
```

6. (Optional) Run database migrations:
```bash
npm run db:migrate
```

6. Seed the database:

   **Method 1: Using Prisma Seed (Recommended)**
   This will clear the database and repopulate it with fresh test data.
   ```bash
   npx prisma db seed
   # OR
   npm run db:seed
   ```

   **Method 2: Using SQL Dump**
   Alternatively, you can import the raw SQL data:
   ```bash
   psql $DATABASE_URL < prisma/seed.sql
   ```

7. Start development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the application.

## Test Accounts

After seeding, you can use these accounts:

| Role | Email | Password |
|------|-------|----------|
| Recruiter | recruiter@talentscout.com | password123 |
| Candidate | c1@email.com | password123 |
| Candidate | c2@email.com | password123 |
| Admin | admin@talentscout.com | password123 |

## Project Structure

```
├── prisma/
│   ├── schema.prisma    # Database schema
│   └── seed.ts          # Seed data
├── src/
│   ├── app/             # Next.js App Router
│   │   ├── api/         # API routes
│   │   ├── dashboard/   # Dashboard pages
│   │   └── assessment/  # Assessment interface
│   ├── components/      # React components
│   ├── lib/             # Utilities
│   └── types/           # TypeScript types
└── public/              # Static assets
```

## Features

- **Recruiter Portal**: Create jobs, design assessments, review candidates
- **Candidate Portal**: Browse jobs, apply, take assessments
- **Assessment Engine**: Timed tests with MCQ, coding, and essay questions
- **Auto-Grading**: Automatic scoring for objective questions
- **Application Tracking**: Track candidates through hiring stages
