# Weather-Based Travel Date Suggester 🌤️

A PydanticAI agent that suggests the best travel dates based on real-time weather forecasts using MCP (Model Context Protocol) servers.

---

## What It Does

This agent takes a travel destination and date range from the user, checks the weather forecast, and suggests the best dates to travel based on temperature and rainfall conditions.

---

## Requirements

- Python 3.12+
- AMD Developer Cloud (or any environment with ROCm/GPU support)
- vLLM server running with Qwen3-30B-A3B model

---

## Installation

Install the required MCP servers:

```bash
pip install mcp-server-time
pip install mcp-weather-server
```

---

## Setup

### 1. Start the vLLM Server

```bash
VLLM_USE_TRITON_FLASH_ATTN=0 \
vllm serve Qwen/Qwen3-30B-A3B \
    --served-model-name Qwen3-30B-A3B \
    --api-key abc-123 \
    --port 8000 \
    --enable-auto-tool-choice \
    --tool-call-parser hermes \
    --trust-remote-code
```

### 2. Set Environment Variables

```bash
export LLM_API_KEY="abc-123"
export LLM_BASE_URL="http://localhost:8000/v1"
export LLM_MODEL="Qwen3-30B-A3B"
```

---

## Usage

```python
from pydantic_ai import Agent
from pydantic_ai.mcp import MCPServerStdio

# Define MCP servers
time_server = MCPServerStdio(
    "python",
    args=["-m", "mcp_server_time", "--local-timezone=America/New_York"],
)

weather_server = MCPServerStdio(
    "python",
    args=["-m", "mcp_weather_server"],
)

# Create agent
agent = Agent(
    model=agent_model,
    mcp_servers=[time_server, weather_server],
    system_prompt="""
        You are a travel assistant. When asked about travel dates:
        1. Check the weather forecast for the destination
        2. Look for dates with mild temperatures and low rainfall
        3. Suggest 2-3 flexible date ranges
        4. Briefly explain why each date range is good or bad
    """
)

# Run the agent
async with agent.run_mcp_servers():
    result = await agent.run(
        "I want to travel to Paris in the next 10 days, "
        "what are the best dates based on the weather?"
    )
    print(result.data)
```

---

## Important Notes

- Weather forecasts are only available for **up to ~14 days** in the future. Asking for dates months ahead will not return forecast data.
- The agent uses the **Open-Meteo API** via the weather MCP server — no API key required.
- Always ask for travel dates **within the next 2 weeks** for best results.

---

## Example Query

```python
"I want to travel to Budapest in the next 10 days,
suggest best dates where weather is not too hot"
```

---



## Tools Used

- **PydanticAI** — Agent framework
- **vLLM** — LLM inference server
- **Qwen3-30B-A3B** — Language model
- **mcp-server-time** — Time and timezone tool
- **mcp-weather-server** — Weather forecast tool (Open-Meteo)
- **AMD Developer Cloud** — GPU infrastructure (MI300X)