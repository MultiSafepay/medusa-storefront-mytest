<p align="center">
  <a href="https://www.medusajs.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://user-images.githubusercontent.com/59018053/229103275-b5e482bb-4601-46e6-8142-244f531cebdb.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://user-images.githubusercontent.com/59018053/229103726-e5b529a3-9b3f-4970-8a1f-c6af37f087bf.svg">
    <img alt="Medusa logo" src="https://user-images.githubusercontent.com/59018053/229103726-e5b529a3-9b3f-4970-8a1f-c6af37f087bf.svg">
    </picture>
  </a>
</p>

<h1 align="center">
  Coding Challenge - Storefront Application
</h1>

<p align="center">
This repository contains the Storefront Next.js app that connects to the Medusa backend.</p>

### Prerequisites

You should have the Medusa backend server running locally on port 9000. Please refer to the Medusa backend repository README for setup instructions.

**Important:** You must obtain your `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` from the Medusa Admin panel. If you haven't created an admin user yet, follow the instructions in the Medusa backend repository README.

# Overview

This storefront application is built with Next.js 15, Tailwind CSS, and TypeScript, providing full ecommerce storefront functionality that connects to your Medusa backend server.

# Quickstart

### Setting up the environment variables

Navigate into your project directory and set up your environment variables:

```shell
cd medusa-storefront-mytest/
cp .env .env.local
```

Edit `.env.local` and ensure you set your `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` (copy this from the Medusa Admin panel).

### Install dependencies

Use NPM to install all dependencies.

```shell
npm install
```

### Start developing

You are now ready to start up your project.

```shell
npm run dev
```

### Open the code and start customizing

Your site is now running at http://localhost:8000!

# Connecting to the Backend

This storefront connects to the Medusa backend server. Make sure:

1. Your Medusa backend is running on `http://localhost:9000`
2. You have set the `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` in your `.env.local` file
3. CORS settings are properly configured in your Medusa backend to allow requests from `http://localhost:8000`

Refer to the Medusa backend repository README for detailed backend setup instructions, including how to create an admin user and obtain your publishable key.
