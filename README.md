# 🌦️ Weather App – Model Context Protocol (MCP)

A Weather Application built using the **Model Context Protocol (MCP)** that enables AI applications to interact with weather services through standardized tools.

This project demonstrates how to build and expose weather-related functionality using an MCP server, allowing MCP-compatible AI clients to request weather information through tool calls.

## 🚀 Project Overview

The Weather App uses the Model Context Protocol (MCP) to connect AI applications with weather-related functionality.

Instead of directly integrating weather APIs into an AI application, an MCP server exposes weather capabilities as tools that an MCP-compatible client can discover and invoke.

The project demonstrates the practical implementation of MCP architecture and tool integration using Python.

## ✨ Features

- **MCP Server:** Implements a server using the Model Context Protocol.
- **Weather Tools:** Exposes weather-related functionality through MCP tools.
- **AI Integration:** Allows compatible AI clients to interact with weather functionality.
- **Tool Calling:** Enables AI applications to discover and execute available weather tools.
- **Python Implementation:** Uses Python to implement the server-side functionality.

## 🏗️ Architecture

The application follows the MCP client-server architecture.

```text
       AI Application / MCP Host
                  |
                  |
              MCP Client
                  |
                  | MCP Protocol
                  |
             MCP Server
                  |
                  |
          Weather Tools
                  |
                  |
          Weather Service/API
                  |
                  |
           Weather Data
```

### How It Works

1. The MCP host connects to the Weather MCP server through an MCP client.
2. The client discovers the tools exposed by the server.
3. The AI application selects an appropriate weather tool.
4. The MCP server executes the requested functionality.
5. The server returns the result to the client.
6. The AI application uses the returned weather information to respond to the user.

## 🛠️ Tech Stack

- **Programming Language:** Python
- **Protocol:** Model Context Protocol (MCP)
- **Package Manager:** uv
- **Communication:** MCP transport supported by the server configuration

## 📁 Project Structure

```text
Weather-App/
│
├── server/
│   └── weather.py
│
├── weather.py
├── pyproject.toml
├── uv.lock
└── README.md
```

*Adjust the structure above if your actual repository has different filenames or folders.*

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Weather-App
```

### 2. Install uv

If uv is not installed:

```bash
pip install uv
```

### 3. Create a Virtual Environment

```bash
uv venv
```

### 4. Activate the Environment

**Windows PowerShell:**

```powershell
.venv\Scripts\Activate.ps1
```

### 5. Install Dependencies

```bash
uv sync
```

This installs the dependencies defined in `pyproject.toml` and uses the lockfile for reproducible installation.

## ▶️ Running the Project

Run the MCP server using the entry point configured in your project.

For example:

```bash
uv run python weather.py
```

If your server entry point is inside the `server` directory:

```bash
uv run python server/weather.py
```

Use the command corresponding to your actual server entry point and transport configuration.

## 🔌 MCP Integration

The server can be connected to an MCP-compatible AI client.

The client uses the MCP protocol to:

- Discover available weather tools.
- Send tool execution requests.
- Receive structured results.
- Integrate weather information into AI-generated responses.

## 🎯 Learning Outcomes

Through this project, I explored:

- Understanding the Model Context Protocol architecture.
- Building an MCP server using Python.
- Exposing application functionality as MCP tools.
- Understanding MCP client-server communication.
- Integrating external functionality with AI applications.
- Working with Python environments and dependency management using uv.

## 🔮 Future Improvements

- Add current weather and forecast capabilities.
- Support weather information for multiple locations.
- Improve error handling and input validation.
- Add structured weather responses.
- Integrate with additional MCP-compatible AI clients.

## 📚 References

- [Official MCP Documentation](https://modelcontextprotocol.io/)
- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [uv Documentation](https://docs.astral.sh/uv/)

---

**Built as a hands-on project to explore the Model Context Protocol (MCP) and AI tool integration.**
