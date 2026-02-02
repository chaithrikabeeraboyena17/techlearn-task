TechLearn – Question of the Day (QOTD)

An interactive daily coding challenge platform designed to build consistent problem-solving habits among tech students.

Developed as part of a technical internship assignment, this project demonstrates production-ready frontend practices with a focus on clean architecture, responsive design, and user engagement.

📸 Preview
┌─────────────────────────────────────┐
│     TechLearn - Question of the Day │
├─────────────────────────────────────┤
│                                     │
│   🎯 Today's Challenge              │
│                                     │
│   [Clean, focused question UI]     │
│                                     │
│   💡 Submit Answer  📊 Progress     │
│                                     │
└─────────────────────────────────────┘

✨ Features
Core Functionality

📅 Daily Questions – New technical challenges delivered every day
🎨 Minimal UI – Distraction-free interface focused on learning
📱 Fully Responsive – Seamless experience across all devices
⚡ Lightning Fast – Optimized builds with Vite
♿ Accessible – WCAG compliant for inclusive learning

Technical Excellence

🧩 Component Architecture – Modular, reusable React components
🔧 Type Safety – PropTypes validation for reliability
📏 Code Quality – ESLint configuration for consistent standards
🎯 Performance – Lazy loading and code splitting
🔄 State Management – Efficient React hooks implementation


🛠️ Tech Stack
TechnologyPurposeVersionReactUI Library18.xViteBuild Tool5.xJavaScriptLanguageES6+CSS3StylingModern CSSESLintCode QualityLatest

📁 Project Structure
techlearn-qotd/
├── public/                    # Static assets
│   └── vite.svg
├── src/
│   ├── components/           # React components
│   │   ├── QuestionCard.jsx
│   │   ├── Header.jsx
│   │   └── Footer.jsx
│   ├── lib/                  # Utility functions
│   │   └── helpers.js
│   ├── App.jsx               # Root component
│   ├── main.jsx              # Application entry
│   └── index.css             # Global styles
├── index.html                # HTML template
├── package.json              # Dependencies
├── vite.config.js            # Vite configuration
├── eslint.config.js          # Linting rules
└── README.md                 # Documentation
Architecture Principles
✅ Separation of Concerns – Clear component boundaries
✅ DRY Code – Reusable utilities and components
✅ Scalability – Easy to extend and maintain
✅ Readability – Self-documenting code patterns

🚀 Getting Started
Prerequisites

Node.js v16.0+
npm v7.0+ or yarn v1.22+

Installation

Clone the repository

bash   git clone https://github.com/yourusername/techlearn-qotd.git
   cd techlearn-qotd

Install dependencies

bash   npm install

Start development server

bash   npm run dev
Access at: http://localhost:5173

Build for production

bash   npm run build

Preview production build

bash   npm run preview

📜 Available Scripts
CommandDescriptionnpm run devStart development server with hot reloadnpm run buildCreate optimized production buildnpm run previewPreview production build locallynpm run lintRun ESLint code quality checksnpm run lint:fixAuto-fix linting issues

🌐 Deployment
Recommended Platforms
Vercel (Recommended)
bashnpm i -g vercel
vercel
Netlify
bashnpm run build
# Drag & drop 'dist' folder to Netlify
GitHub Pages
bashnpm run build
# Configure base path in vite.config.js
# Deploy 'dist' folder
Other Options: AWS Amplify, Render, Railway, Cloudflare Pages
