# HML Chemical Enterprises - Billing and Inventory Management System

A comprehensive billing and inventory management system built with Next.js, TypeScript, and Tailwind CSS.

## Features

- Billing System with multiple payment methods
- Item Management with photo upload
- Stock Management
- Sales Reports
- Customer and Supplier Management
- Reports Dashboard
- User Roles and Permissions
- Extra Features (Barcode, QR, SMS integration)
- Settings with logo upload

## Setup

1. Install Node.js (version 18 or higher)
2. Clone or navigate to the project directory
3. Install dependencies:
   ```
   npm install
   ```
4. Place your brand logo in the `public/` folder as `logo.png`
5. Run the development server:
   ```
   npm run dev
   ```
6. Open [http://localhost:3000](http://localhost:3000) in your browser

## Project Structure

- `app/` - Next.js app router pages
- `components/` - React components
- `public/` - Static assets (logo, etc.)

## Adding Brand Logo

1. Save your brand logo as `logo.png` (or update the src in components/Dashboard.tsx)
2. Place it in the `public/` folder
3. The logo will appear in the header

For logo upload in settings, use the Settings section to upload and manage the logo.