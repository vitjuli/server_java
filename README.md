# Ollama API Proxy & Android Client

This project consists of two main components:

1. **Setup-Serveur**: A secure Ollama API proxy server with authentication and CloudFlare tunnel support
2. **TestJavaApp**: An Android application that connects to the Ollama API

## Project Structure

```
.
├── Setup-Serveur/       # Docker-based Ollama proxy server
│   ├── Dockerfile
│   ├── docker-compose.yml
│   ├── nginx-default.conf.template
│   ├── 40-entrypoint-cloudflared.sh
│   └── README.md
├── TestJavaApp/         # Android application
│   ├── app/
│   └── README.md
└── README.md            # This file
```

## Quick Start

### Setup-Serveur (Backend)

See [Setup-Serveur/README.md](Setup-Serveur/README.md) for detailed setup instructions.

**Prerequisites:**
- Docker and Docker Compose
- CloudFlare tunnel token (optional)
- Ollama running on host machine

**Quick setup:**
```bash
cd Setup-Serveur
cp .env.secret.example .env.secret
# Edit .env.secret with your credentials
docker-compose up -d
```

### TestJavaApp (Android Client)

See [TestJavaApp/README.md](TestJavaApp/README.md) for detailed setup instructions.

**Prerequisites:**
- Android Studio
- Android SDK (API 24+)
- Java 8+

**Quick setup:**
```bash
cd TestJavaApp
cp local.properties.example local.properties
# Edit local.properties with your API credentials
# Open in Android Studio and run
```

## Features

### Backend (Setup-Serveur)
- Bearer token authentication for API security
- CORS support for web clients
- CloudFlare tunnel integration for secure remote access
- Nginx reverse proxy with custom timeouts
- Docker-based deployment

### Frontend (TestJavaApp)
- Simple chat interface
- Configurable token limits
- OpenAI-compatible API integration
- Async HTTP requests with OkHttp

## Security Notes

- Never commit `.env.secret` or `local.properties` files
- API keys should be stored securely and never hardcoded
- Use environment variables or secure configuration files
- Review CloudFlare tunnel security settings before deploying

## License

[Choose your license - MIT, Apache 2.0, GPL, etc.]

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.
