# Birthday Wish

A romantic birthday surprise web app for celebrating someone special with a personalized page, photo gallery, love letter, countdown timer, and interactive elements.

## Features

- Personalized birthday surprise experience
- Customizable love letter and photo memories
- Countdown to the celebration date
- Beautiful animated UI and romantic theme system
- Shareable surprise URL generation
- Lightweight React + Vite setup
- Optional backend support for short share links

## Tech Stack

- React
- TypeScript
- Vite
- Tailwind CSS
- Motion animations
- Express / serverless API support for sharing utilities

## Demo

The project is configured to run locally and can also be deployed on Vercel or any Node-compatible hosting environment.

## Prerequisites

- Node.js 18+
- npm
- A Gemini API key if you want to use the AI-powered features in the app
- Optional: MongoDB connection string for short URL persistence

## Local Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/aniilchauhan/Birthday-Wish.git
   cd Birthday-Wish
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create your environment file:
   ```bash
   cp .env.example .env
   ```

4. Fill in the required values in `.env` based on the examples in `.env.example`.

5. Start the development server:
   ```bash
   npm run dev
   ```

## Environment Variables

See `.env.example` for the required configuration keys. At minimum, this project may require:

- `GEMINI_API_KEY`
- `GOOGLE_MAPS_API_KEY`
- `APP_URL`
- `MONGODB_URI`

## Build

```bash
npm run build
```

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Project Notes

This repository is intended for personal and open-source use. Please make sure you have permission to use any images, media, or branding assets included in your own deployment.
