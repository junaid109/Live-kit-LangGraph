# LiveKit LangGraph AI Interviewer

A real-time AI voice interviewer powered by LiveKit and LangGraph. This application demonstrates how to build an intelligent conversational AI that can conduct interviews using voice interactions.

## Features

- 🎤 **Real-time Voice Communication**: Built with LiveKit for low-latency audio streaming
- 🧠 **Intelligent Conversation**: Powered by LangGraph for sophisticated dialogue management
- 🤖 **AI Interviewer**: Conducts structured interviews with dynamic questioning
- 🔄 **State Management**: Maintains conversation context and interview state
- 🌐 **Web-based Interface**: Simple and responsive user interface

## Technology Stack

- **Backend**: Python
- **Real-time Communication**: LiveKit
- **AI/Conversation Logic**: LangGraph
- **Voice Processing**: LiveKit's audio capabilities
- **Frontend**: Web-based client (HTML/CSS/JavaScript)

## Prerequisites

Before you begin, ensure you have the following installed:

- Python 3.8 or higher
- LiveKit CLI (`lk`)
- Node.js and npm (for frontend dependencies)
- A LiveKit Cloud account or self-hosted LiveKit server

## Installation

### 1. Clone the Repository

```bash
git clone git@github.com:junaid109/Live-kit-LangGraph.git
cd Live-kit-LangGraph
```

### 2. Set up Python Environment

```bash
# Create a virtual environment
python -m venv venv

# Activate the virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### 3. Install LiveKit CLI

If you haven't already installed the LiveKit CLI:

```bash
# On Windows with PowerShell
irm https://get.livekit.io/cli-windows | iex

# Or download from GitHub releases
# https://github.com/livekit/livekit-cli/releases
```

### 4. Set up LiveKit

1. Create a LiveKit Cloud account or set up a self-hosted server
2. Generate API keys in your LiveKit dashboard
3. Set up environment variables:

```bash
# Create a .env file
cp .env.example .env
```

Edit the `.env` file with your LiveKit credentials:

```
LIVEKIT_API_KEY=your_api_key
LIVEKIT_API_SECRET=your_api_secret
LIVEKIT_URL=wss://your-livekit-server.com
```

## Usage

### 1. Start the Backend Server

```bash
python main.py
```

The server will start on `http://localhost:8000` by default.

### 2. Open the Web Interface

Open your web browser and navigate to `http://localhost:8000` to access the AI interviewer interface.

### 3. Grant Microphone Permissions

When prompted, allow the browser to access your microphone for voice communication.

## Project Structure

```
Live-kit-LangGraph/
├── main.py                 # Main application server
├── requirements.txt        # Python dependencies
├── .env.example           # Environment variables template
├── static/                # Static web assets
│   ├── index.html         # Main web interface
│   ├── style.css          # Styling
│   └── script.js          # Client-side JavaScript
├── agents/                # LangGraph agent definitions
│   └── interviewer.py     # AI interviewer agent
└── utils/                 # Utility functions
    └── audio.py           # Audio processing helpers
```

## Configuration

### Environment Variables

- `LIVEKIT_API_KEY`: Your LiveKit API key
- `LIVEKIT_API_SECRET`: Your LiveKit API secret
- `LIVEKIT_URL`: Your LiveKit server URL
- `PORT`: Server port (default: 8000)

### Customizing the Interviewer

You can modify the interviewer's behavior by editing the agent configuration in `agents/interviewer.py`:

- Change interview questions
- Adjust conversation flow
- Modify response patterns
- Add new interview types

## API Endpoints

- `GET /`: Main web interface
- `POST /token`: Generate LiveKit access token
- `WebSocket /ws`: Real-time communication endpoint

## Development

### Running in Development Mode

```bash
# Install development dependencies
pip install -r requirements-dev.txt

# Run with auto-reload
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Testing

```bash
# Run tests
pytest

# Run with coverage
pytest --cov=.
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [LiveKit](https://livekit.io/) for real-time communication infrastructure
- [LangGraph](https://langchain-ai.github.io/langgraph/) for conversation management
- The open-source community for inspiration and tools

## Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/junaid109/Live-kit-LangGraph/issues) page
2. Create a new issue with detailed information
3. Join our community discussions

---

Built with ❤️ using LiveKit and LangGraph
