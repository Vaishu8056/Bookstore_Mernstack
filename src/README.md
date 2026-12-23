Bookstore Management System

A full-stack MERN (MongoDB, Express.js, React, Node.js) web application for managing a bookstore inventory with complete Create, Read, Update, and Delete (CRUD) functionality.

Key Features

• Inventory Dashboard (/): Displays all stored books with count summaries and quick navigation actions.
• Add New Book (/books/create): Form interface with field validation to add new book records (title, author, publishYear).
• Book Details (/books/details/:id): Dedicated detail view displaying individual book metadata and timestamps.
• Edit Book (/books/edit/:id): Pre-populated update workflow to modify existing book entries.
• Delete Book (/books/delete/:id): Confirmation view to safely remove books from the database.

Project Structure

• models/bookModels.js — Mongoose schema defining book fields (title, author, publishYear) and timestamps.
• routes/booksRoute.js — Express REST API routes handling CRUD operations and input validation.
• index.js & config.js — Backend Express server and MongoDB configuration.
• src/ — React frontend (App.jsx, main.jsx, pages/, and components/).

Backend API Endpoints

• POST /books — Validates required fields (title, author, publishYear) and creates a new book document.
• GET /books — Retrieves the complete list of books along with the total record count.
• GET /books/:id — Fetches a single book record by its MongoDB _id.
• PUT /books/:id — Validates input and updates an existing book by _id.
• DELETE /books/:id — Deletes a specific book record by _id.

Local Setup

1. Clone the repository and install dependencies:bash
npm install
Use code with caution.
2. Configure your MongoDB connection URI and port inside config.js.
3. Start the backend server:bash
node index.js
Use code with caution.
4. Start the React frontend development server:bash
npm run dev
Use code with caution.
