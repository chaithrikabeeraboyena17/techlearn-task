TechLearn – Question of the Day (QOTD) - Assignmnet

An interactive Question of the Day (QOTD) web interface built to encourage daily problem-solving and consistent learning among tech students.
This project was developed as part of an internship assignment and focuses on clean UI, scalable architecture, and real-world frontend practices.

🌟 Overview

The QOTD interface presents a new technical question each day in a clean, distraction-free environment.
It is designed to motivate learners to think, code, and engage regularly while providing a smooth and responsive user experience.

🔥 Key Highlights

🗓️ Daily Tech Question Experience
Displays a focused question prompt to build daily learning habits.

🎯 Minimal & Intuitive UI
Designed to keep users engaged without unnecessary clutter.

📱 Fully Responsive Design
Optimized for desktops, tablets, and mobile devices.

🧩 Reusable Component Architecture
Built with modular React components for scalability and maintainability.

⚡ High Performance
Powered by Vite for fast development and optimized production builds.

🧑‍💻 Tech Stack
Technology	Role
React 18	Component-based UI development
Vite	Fast build tool and dev server
JavaScript (ES6+)	Modern language features
CSS	Component-level and global styling
ESLint	Code quality and linting
🗂️ Folder Structure
techlearn-qotd/
├── public/                 # Static files
├── src/
│   ├── components/         # Reusable UI components
│   ├── App.jsx             # Main application component
│   ├── main.jsx            # Entry point
│   ├── index.css           # Global styles
│   └── lib/                # Utility functions
├── index.html              # Base HTML template
├── package.json            # Project dependencies
├── vite.config.js          # Vite configuration
└── eslint.config.js        # Linting rules


Architecture Principles

Clear separation of concerns

Easy-to-extend component structure

Readable and maintainable codebase

⚙️ Setup & Usage
Requirements

Node.js v16+

npm (or yarn)

Steps to Run Locally

Clone the repository

git clone <repository-url>
cd techlearn-qotd


Install dependencies

npm install


Start development server

npm run dev


App runs at: http://localhost:5173

Build for production

npm run build


Preview production build

npm run preview

📜 Scripts
Script	Purpose
npm run dev	Start development server
npm run build	Generate production build
npm run preview	Preview build locally
npm run lint	Run ESLint checks
🚀 Deployment Options

This project can be easily deployed on:

Vercel (recommended for React + Vite)

Netlify

GitHub Pages

AWS S3 + CloudFront

🔮 Planned Improvements

Category-based questions (DSA, Web, Core CS)

Answer submission and evaluation

Progress tracking and streaks

Dark mode UI

Animations and micro-interactions

Backend/API integration for dynamic QOTD

Clean UI/UX thinking

Production-ready project structure
