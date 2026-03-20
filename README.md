# Personal Portfolio

A personal portfolio website built with **React** and **Bootstrap** to showcase projects, skills, and contact information in a clean and responsive layout.

This project was originally created as a portfolio website and includes a frontend built with React plus a small Express/Nodemailer backend for handling contact form submissions.

## Features

- Responsive personal portfolio layout
- Smooth and modern UI built with Bootstrap
- Project showcase section
- Skills / about presentation
- Contact form
- Basic email sending backend with Express and Nodemailer
- Simple animations for a more interactive experience

## Tech Stack

### Frontend
- React
- Bootstrap
- React-Bootstrap
- Animate.css
- React Router DOM
- React Router Hash Link

### Backend
- Express
- Nodemailer
- CORS

## Project Structure

```bash
personal-portfolio/
├── public/
├── src/
├── server.js
├── package.json
└── README.md
Installation

Clone the repository:

git clone https://github.com/therewon/personal-portfolio.git

Move into the project directory:

cd personal-portfolio

Install dependencies:

npm install
Run the Frontend
npm start

The app will run in development mode at:

http://localhost:3000
Build for Production
npm run build

This creates an optimized production build inside the build folder.

Contact Form Backend

This project also includes a small Express server for handling contact form submissions.

To run the backend server:

node server.js

By default, the backend runs on:

http://localhost:5000
Environment / Email Setup

Before using the contact form backend, make sure to configure your email credentials properly.

Recommended approach:

Store email credentials in environment variables

Do not hardcode sensitive credentials in server.js

Example variables:

EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
Notes

This project was originally built with Create React App

The backend uses Nodemailer to send contact form messages

If you plan to deploy this project, you may want to improve environment variable handling and backend security

Possible Future Improvements

Migrate from Create React App to Vite or Next.js

Improve project section design

Add dark mode

Add form validation and toast notifications

Deploy frontend and backend separately

Use environment variables securely for email credentials

Improve SEO and performance
