# CommunicationHub

A full-stack communication application with a React frontend and Node.js/Express backend.

## Project Structure

```
communicationhub/
├── Frontend/          # React.js application
├── Backend/           # Node.js/Express API server
└── README.md          # This file
```

## Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v14 or higher)
- **npm** (comes with Node.js)
- **Git**

## Getting Started

### 1. Clone the Repository

```bash
git clone <repository-url>
cd communicationhub
```

### 2. Install Dependencies

#### Backend Setup

```bash
cd Backend
npm install
```

#### Frontend Setup

```bash
cd Frontend
npm install
```

## Running the Application

### Running the Backend

1. Navigate to the Backend directory:
```bash
cd Backend
```

2. Start the server:
```bash
npm start
```

The backend server will run on `http://localhost:5000` (or the port specified in your environment configuration).

### Running the Frontend

1. Navigate to the Frontend directory:
```bash
cd Frontend
```

2. Start the development server:
```bash
npm run dev
```

The frontend will typically run on `http://localhost:5173` and automatically open in your browser.

## Running Both Simultaneously

If you want to run both the backend and frontend at the same time:

1. Open two terminal windows/tabs
2. In the first terminal:
```bash
cd Backend
npm start
```
3. In the second terminal:
```bash
cd Frontend
npm run dev
```

## Technology Stack

- **Frontend**: React.js with Vite
- **Backend**: Node.js with Express
- **Build Tool**: Vite (Frontend)

## Available Scripts

### Backend
- `npm start` - Start the backend server
- `npm test` - Run tests (if configured)

### Frontend
- `npm run dev` - Start the development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build

## Environment Configuration

Create a `.env` file in the Backend directory with the necessary environment variables:
```
PORT=5000
DATABASE_URL=<your-database-url>
NODE_ENV=development
```

## Troubleshooting

- **Port already in use**: Change the port in environment variables
- **Dependencies not installing**: Try deleting `node_modules` and `package-lock.json`, then run `npm install` again
- **Module not found errors**: Ensure all dependencies are installed with `npm install`

## Contributing

1. Create a feature branch
2. Make your changes
3. Commit your changes
4. Push to the repository
5. Create a Pull Request


## Support

For issues or questions, please open an issue in the repository.
