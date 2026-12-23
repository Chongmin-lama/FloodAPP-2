# FloodAPP

A full-stack flood monitoring, reporting, and emergency alert web application built with Next.js, TypeScript, and Tailwind CSS.

## Overview
FloodAPP is designed to help communities and responders track flood conditions, manage incident data, and coordinate real-time alerts through a centralized web platform.

## Tech Stack
- **Frontend:** Next.js (App Router), React, TypeScript, Tailwind CSS
- **Backend & Middleware:** Next.js Server Actions / API Routes, Custom Middleware (`middleware.ts`)
- **Database:** SQL (`migration-script.sql`)

## Project Structure
```text
├── app/                  # Application routes, pages, and API handlers
├── lib/                  # Core utilities, database helpers, and shared logic
├── middleware.ts         # Request authentication and routing middleware
├── migration-script.sql  # Database schema and initial setup script
└── tailwind.config.js    # UI styling configuration
```

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn
- A compatible SQL database instance

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com
   cd FloodAPP-2
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up the database using the provided schema:
   ```bash
   # Execute migration-script.sql against your SQL database
   ```

4. Configure your environment variables in `.env.local` (database connection URL, API keys, etc.).

5. Run the development server:
   ```bash
   npm run dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.
