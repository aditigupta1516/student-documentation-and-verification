React Login → Get Started → Verify Flow

This is a simple React application that demonstrates a user authentication flow with a login/signup page, a Get Started page, and a Verify page. The entire flow is contained in one React project and can be easily extended.

Features

Login Page – Users can log in with email and password.

Signup Page – Users can create a new account.

Get Started Page – After login/signup, users are redirected here.

Verify Page – After clicking “Get Started”, users go to the verification page.

Persistent Login – User data is saved in localStorage.

Single-page App (SPA) – Uses React Router for routing.

Folder Structure
src/
 ├─ index.js         # Entry point
 ├─ App.js           # Main app and routing
 ├─ index.css        # Styles

All components (Login, Signup, GetStarted, Verify) can be in App.js for simplicity.

Installation

Clone the repo:

git clone <your-repo-url>

Install dependencies:

npm install

Start the development server:

npm start

The app will run at http://localhost:3000.

Usage

Open the app in your browser.

Signup or login.

After login/signup, you are redirected to the Get Started page.

Click Get Started to go to the Verify page.

Technologies Used

React – Frontend library

React Router DOM – Routing between pages

LocalStorage – To persist user login

JavaScript, HTML, CSS – Core web technologies

Notes

This project uses a simple mock authentication (no backend). You can integrate your own API for real login/signup.

All routing is done in a single React app; no separate pages are needed.
