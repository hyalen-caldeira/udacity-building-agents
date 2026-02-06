# UdaPlay - AI Game Research Agent

An AI-powered research agent for the video game industry, built with RAG (Retrieval-Augmented Generation) and tool-calling capabilities. UdaPlay can answer questions about video games using a local vector database and web search.

## Getting Started

### Prerequisites

- Python 3.11+
- [OpenAI API key](https://platform.openai.com/api-keys)
- [Tavily API key](https://app.tavily.com/)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/hyalen-caldeira/udacity-building-agents.git
   cd udacity-building-agents
   ```

2. Create and activate a virtual environment:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Configure environment variables:
   ```bash
   cp .env.example .env
   ```
   Then edit `.env` and add your API keys:
   ```
   OPENAI_API_KEY=your_openai_api_key_here
   TAVILY_API_KEY=your_tavily_api_key_here
   ```

### Running the Notebooks

Complete the notebooks in order:

```bash
jupyter notebook starter/Udaplay_01_starter_project.ipynb  # Part 1: RAG / Vector DB
jupyter notebook starter/Udaplay_02_starter_project.ipynb  # Part 2: Agent implementation
```

## Project Structure

```
├── starter/
│   ├── games/                              # JSON files with video game data
│   ├── lib/                                # Core library modules
│   │   ├── agents.py                       # Agent orchestration (state machine pattern)
│   │   ├── llm.py                          # OpenAI API wrapper with tool support
│   │   ├── rag.py                          # RAG pipeline: Retrieve → Augment → Generate
│   │   ├── memory.py                       # Short-term and long-term memory
│   │   ├── vector_db.py                    # ChromaDB wrapper
│   │   ├── tooling.py                      # Tool decorator for function calling
│   │   ├── messages.py                     # Pydantic message types
│   │   ├── state_machine.py                # Generic state machine framework
│   │   ├── evaluation.py                   # Agent evaluation framework
│   │   ├── documents.py                    # Document and Corpus data structures
│   │   ├── loaders.py                      # PDF document loader
│   │   └── parsers.py                      # LLM output parsers
│   ├── Udaplay_01_starter_project.ipynb    # Part 1: Vector DB setup
│   └── Udaplay_02_starter_project.ipynb    # Part 2: Agent implementation
├── requirements.txt
└── .env.example
```

## Part 1: Offline RAG

Build a vector database using ChromaDB to store and retrieve video game information:

- Set up ChromaDB as a persistent client
- Create a collection with appropriate embedding functions
- Process and index game data from 15 JSON files (Name, Platform, Genre, Publisher, Description, Year of Release)

## Part 2: AI Agent Development

Build an intelligent agent that combines local knowledge with web search:

**Tools to implement:**
1. `retrieve_game` - Query the ChromaDB vector database for game information
2. `evaluate_retrieval` - Use LLM-as-judge to assess retrieval quality
3. `game_web_search` - Tavily web search for external information

**Agent capabilities:**
- Answer questions using internal knowledge (RAG)
- Search the web when local knowledge is insufficient
- Maintain conversation state
- Return structured outputs

## Testing

After completing both parts, test the agent with queries like:

- "When was Pokemon Gold and Silver released?"
- "Which one was the first 3D platformer Mario game?"
- "Was Mortal Kombat X released for PlayStation 5?"

## Built With

- [OpenAI](https://platform.openai.com/) - GPT-4o-mini for LLM inference
- [ChromaDB](https://www.trychroma.com/) - Vector database for game data storage and retrieval
- [Tavily](https://tavily.com/) - Web search API for external information
- [Pydantic](https://docs.pydantic.dev/) - Data validation and message types

## License

[License](LICENSE.md)
