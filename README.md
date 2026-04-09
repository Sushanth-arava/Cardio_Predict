# CardioPredict Healthcare Website

An AI-powered cardiovascular risk assessment web app. Users enter their health data to receive an instant heart disease risk prediction, personalized diet/exercise recommendations, and nearby cardiologist search.

Original design: [Figma](https://www.figma.com/design/hlEmzp025hjfah8Pp4xABh/CardioPredict-Healthcare-Website)

## Tech Stack

- **Frontend:** React 18, TypeScript, Vite, Tailwind CSS
- **UI Components:** Radix UI, shadcn/ui, Lucide React
- **Backend:** Python (separate repo) — required for predictions and doctor search

## Getting Started

### Prerequisites

- Node.js 18+
- A running instance of the CardioPredict Python backend

### Setup

```bash
npm install
```

Copy the example env file and set your backend URL:

```bash
cp .env.example .env
```

**.env**
```
VITE_API_BASE_URL=http://127.0.0.1:8000
```

### Development

```bash
npm run dev
```

Opens at [http://localhost:3000](http://localhost:3000).

### Production Build

```bash
npm run build
```

Output goes to `build/`.

## Deployment (Vercel)

1. Deploy the Python backend and get its public URL.
2. In Vercel project settings, add the environment variable:
   ```
   VITE_API_BASE_URL=https://your-backend-url.com
   ```
3. Push to your git remote — Vercel will build and deploy automatically.

The `vercel.json` is already configured with the correct build command and output directory.

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `VITE_API_BASE_URL` | Base URL of the Python backend API | `http://127.0.0.1:8000` |

## Features

- Heart disease risk prediction via ML model
- Personalized AI recommendations (diet, exercise, lifestyle, stress management)
- Heart-healthy diet plan with meal breakdown
- Nearby cardiologist search by ZIP code or city
- FAQ section

## Disclaimer

For informational purposes only. Not a substitute for professional medical advice. Always consult a qualified healthcare provider for diagnosis and treatment.
