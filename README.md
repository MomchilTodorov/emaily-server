# Emaily Server

A Node.js backend using Express, MongoDB, Mongoose,
Passport and Google OAuth authentication.

## Architecture

- models: database models
- routes: authentication routes
- services: authentication services
- index.js: application entry point

## Installation

    npm ci

## Configuration

Create a local config/keys.js configuration file.
The application requires a MongoDB connection URI,
a cookie signing key and Google OAuth credentials.

Never commit real credentials to version control.

## Running the server

Development:

    npm run dev

Standard startup:

    npm start

The default port is 5000 and can be overridden
using the PORT environment variable.

## Compatibility

This is a legacy project originally configured
for Node.js 10.15.3 and npm 6.4.1.
Dependencies and runtime versions should be reviewed
before production deployment.
