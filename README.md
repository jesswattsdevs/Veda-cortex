## Veda-Cortex is a personalized hair care web app that helps users understand their hair profile, receive a recommended routine, and review product suggestions based on a guided quiz.

## Features
Interactive hair quiz with image-based answer choices
Personalized hair profile results
Custom routine recommendations
Product recommendation and save flow
Dashboard for tracking routine progress and saved products
Optional Firebase integration for saving login activity and quiz results
Tech Stack
Next.js
React
TypeScript
Tailwind CSS
Firebase / Firestore
Radix UI components
Lucide React icons
How to Run Locally
Recruiters and reviewers can run the project on their own machine with the steps below.

## Instructions
1. Clone the repository
git clone https://github.com/aakiwowo/Veda-Cortex.git
cd Veda-Cortex
2. Install dependencies
npm install
3. Add environment variables
Create a .env.local file in the root of the project.

You can copy the example file:

cp .env.example .env.local
Then replace the placeholder values with your Firebase project settings:

NEXT_PUBLIC_FIREBASE_API_KEY=your-api-key
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your-project.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=your-project-id
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your-project.firebasestorage.app
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your-messaging-sender-id
NEXT_PUBLIC_FIREBASE_APP_ID=your-app-id
Firebase is optional for viewing the UI. Without Firebase keys, the app still loads, but login events and quiz results will not be saved.

4. Start the development server
npm run dev
Open the app in your browser:

http://localhost:3000
Available Scripts
npm run dev
Starts the local development server.

npm run build
Creates a production build.

npm run start
Runs the production build locally.

npm run lint
Runs lint checks.

npm run test
Runs the test suite.

## Project Structure
app/                 Main Next.js app entry files
components/          UI screens and reusable components
components/ui/       Shared UI primitives
lib/                 App state, Firebase helpers, quiz data, utilities
public/              Static images and assets
styles/              Global style support
test/                Test setup and test files
Notes for Reviewers
The main user flow starts on the landing page.
Select "Take Hair Quiz" to answer the quiz questions.
After submitting the quiz, the app displays a personalized profile, routine steps, and recommended products.
Saving results takes the user to the dashboard, where routine progress and saved products can be reviewed.
The login form is a demo flow. Passwords are not stored by this app.
Author
Built by Jessica Watts, Ademola Akiwowo, Isiah Butts, Britney Familia Espinosa.
