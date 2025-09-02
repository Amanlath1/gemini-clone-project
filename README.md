# Gemini Clone

A conversational AI application built with a React frontend and a Node.js/Express backend, powered by the Google Gemini API.

This project demonstrates a secure and scalable approach to building an AI chatbot by separating the frontend and backend, ensuring the Gemini API key is not exposed on the client side.

## Features

* **Secure API Calls:** All requests to the Gemini API are proxied through a Node.js backend to protect your API key.
* **Conversational Interface:** A clean, user-friendly chat interface for seamless interaction.
* **Markdown Rendering:** Displays rich text responses from the Gemini model using Markdown.
* **Responsive Design:** A simple, modern UI that works on both desktop and mobile devices.

## Getting Started

Follow these steps to set up and run the project.

### Prerequisites

* Node.js (v18 or higher)
* npm
* A Gemini API key from Google AI Studio

### Installation

1.  **Clone the repository:**
    ```bash
    git clone <your-repository-url>
    cd gemini-clone
    ```

2.  **Set up the backend:**
    ```bash
    cd backend
    npm install
    ```

3.  **Configure your API key:**
    Create a `.env` file in the `backend` folder and add your Gemini API key.
    ```env
    GEMINI_API_KEY="YOUR_API_KEY_HERE"
    ```
    *Replace `YOUR_API_KEY_HERE` with your actual key.*

4.  **Set up the frontend:**
    ```bash
    cd ../frontend
    npm install
    ```

### Running the Application

This project requires both the backend and frontend servers to be running simultaneously.

1.  **Start the backend server:**
    Open a new terminal, navigate to the `backend` directory, and run:
    ```bash
    npm start
    ```
    The server will start on `http://localhost:3001` or its assigned Gitpod URL.

2.  **Start the frontend application:**
    Open a separate terminal, navigate to the `frontend` directory, and run:
    ```bash
    npm start
    ```
    The React app will open in your browser on `http://localhost:3000` or its assigned Gitpod URL.

## Troubleshooting

If you encounter an error, it is likely a connection issue between the frontend and backend.

* **`net::ERR_BLOCKED_BY_CLIENT`:** This is usually caused by an ad-blocker or privacy extension. Disable it for `localhost` (or your Gitpod domain) to allow the connection.
* **`404 Not Found`:** This means the frontend is sending a request to the wrong URL. Ensure the `API_URL` in `frontend/src/App.jsx` exactly matches the backend route. It should be `http://localhost:3001/api/gemini` (or the full Gitpod URL).

## Contributing

Feel free to fork this repository, submit issues, or create pull requests.
```eof
