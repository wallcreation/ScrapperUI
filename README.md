# ScrapperUI

A modern web interface for scraping and managing quotes from BrainyQuote. This application allows you to:

- Search for quotes by topic
- View scraped quotes in real-time
- Download quotes in JSON or CSV format
- Monitor scraping job status

## Features

- **Real-time Updates**: Uses WebSockets to show quotes as they're being scraped
- **Responsive Design**: Works on both desktop and mobile devices
- **Multiple Export Formats**: Download your quotes in JSON or CSV format
- **Job Management**: Start, stop, and monitor scraping jobs
- **Error Handling**: Comprehensive error handling and user feedback

## Prerequisites

- Node.js 16.x or later
- npm, yarn, or pnpm
- Backend API server (see Backend Setup section)

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/ScrapperUI.git
   cd ScrapperUI
   ```

2. Install dependencies:
   ```bash
   # Using npm
   npm install
   
   # Or using yarn
   yarn install
   
   # Or using pnpm
   pnpm install
   ```

## Configuration

Create a `.env` file in the root directory with the following variables:

```env
# API Configuration
API_BASE_URL=http://localhost:8000
WS_URL=ws://localhost:8000
```

## Development

To start the development server:

```bash
# Using npm
npm run dev

# Using yarn
yarn dev

# Using pnpm
pnpm dev
```

The application will be available at `http://localhost:3000`

## Production Build

To create a production build:

```bash
# Build the application
npm run build

# Preview the production build
npm run preview
```

## Backend Setup

This application requires a backend API server to function. The backend should provide the following endpoints:

- `POST /jobs/start` - Start a new scraping job
  - Request body: `{ "topics": "topic-name" }`
  - Response: `{ "job_id": "unique-job-id" }`

- `POST /jobs/stop` - Stop a running job
  - Request body: `{ "job_id": "job-id" }`
  - Response: `{ "job_id": "job-id" }`

- `GET /jobs/{job_id}/monitor` - WebSocket endpoint for real-time updates

## Usage

1. Enter a topic in the search box (e.g., "success", "motivation", "love")
2. Click "Start" to begin scraping quotes
3. View quotes as they're being scraped in real-time
4. Click "Stop" to stop the current job
5. Use the "Download" button to export quotes in your preferred format

## Project Structure

```
scrapper-ui/
├── app/                    # Main application code
│   ├── app.vue             # Main application component
│   └── ...
├── public/                 # Static files
├── package.json            # Project dependencies and scripts
└── README.md               # This file
```

## Dependencies

- Vue 3 - Progressive JavaScript framework
- Nuxt 3 - Vue framework for building modern web applications
- Tailwind CSS - Utility-first CSS framework
- WebSocket - For real-time communication with the backend