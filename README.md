# AI Video Generator

An AI-powered video generation application that creates videos from images and text prompts using Stable Video Diffusion.

## Features

- Upload images (PNG, JPG)
- Provide text prompts to guide video generation
- AI-powered video creation using Replicate's Stable Video Diffusion model
- Download generated videos
- Beautiful, responsive UI with dark mode support

## Setup

### Prerequisites

- Node.js 18+ installed
- A Replicate API token (get one at [replicate.com](https://replicate.com))

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Design-Arena-Gens/agentic-2f05adf8.git
cd agentic-2f05adf8
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
```bash
cp .env.example .env.local
```

4. Add your Replicate API token to `.env.local`:
```
REPLICATE_API_TOKEN=your_actual_replicate_api_token
```

### Running Locally

Start the development server:
```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Deployment

This application is configured to deploy on Vercel:

1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add the `REPLICATE_API_TOKEN` environment variable in Vercel project settings
4. Deploy

## Technology Stack

- Next.js 15
- React 19
- TypeScript
- Tailwind CSS
- Replicate AI (Stable Video Diffusion)
- Lucide React (icons)

## How It Works

1. Users upload an image file
2. Users provide a text prompt describing the desired video
3. The image is sent to Replicate's Stable Video Diffusion model
4. The AI generates a short video based on the input image
5. The generated video is displayed and can be downloaded

## API

### POST /api/generate-video

Generates a video from an image and prompt.

**Request:**
- Content-Type: multipart/form-data
- Body:
  - `image`: Image file (File)
  - `prompt`: Text description (string)

**Response:**
```json
{
  "videoUrl": "https://..."
}
```

## License

MIT
