# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UdaPlay is an AI-powered research agent for video games. The project teaches building AI agents with RAG (Retrieval-Augmented Generation) and tool-calling capabilities through two Jupyter notebooks.

## Setup Commands

```bash
# Install dependencies
pip install -r requirements.txt

# Configure environment (requires OPENAI_API_KEY and TAVILY_API_KEY)
cp .env.example .env

# Run notebooks
jupyter notebook starter/Udaplay_01_starter_project.ipynb  # Part 1: RAG/Vector DB
jupyter notebook starter/Udaplay_02_starter_project.ipynb  # Part 2: Agent implementation
```

## Architecture

### Core Library Modules (`starter/lib/`)

| Module | Purpose |
|--------|---------|
| `state_machine.py` | Generic state machine framework: `StateMachine`, `Step`, `EntryPoint`, `Termination`, `Run`, `Snapshot`, `Resource` |
| `agents.py` | Agent orchestration with state machine pattern (`Agent`, `AgentState`) |
| `llm.py` | OpenAI API wrapper with tool support and structured outputs |
| `rag.py` | Three-step RAG pipeline: Retrieve → Augment → Generate |
| `messages.py` | Pydantic message types: `SystemMessage`, `UserMessage`, `AIMessage`, `ToolMessage` |
| `memory.py` | `ShortTermMemory` (session-based) and `LongTermMemory` (vector-based) |
| `vector_db.py` | ChromaDB wrapper: `VectorStore`, `VectorStoreManager`, `CorpusLoaderService` |
| `tooling.py` | Tool decorator and `Tool` class for OpenAI function calling |
| `documents.py` | `Document` and `Corpus` data structures |
| `evaluation.py` | Agent evaluation framework with single-step, trajectory, and final-response modes |
| `loaders.py` | PDF document loader for RAG |
| `parsers.py` | LLM output parsing: `StrOutputParser`, `JsonOutputParser`, `PydanticOutputParser`, `ToolOutputParser` |

### Key Design Patterns

**State Machine Pattern**: Both `Agent` and `RAG` classes use `StateMachine` from `state_machine.py`. Steps execute logic functions that receive state (and optionally resources) and return partial state updates. Transitions can be conditional based on state.

Agent flow: `EntryPoint → message_prep → llm_processor → [tool_executor → llm_processor | termination]`

RAG flow: `EntryPoint → retrieve → augment → generate → termination`

**Resource Injection**: Steps can accept a second `Resource` parameter for shared dependencies (LLM, VectorStore). Check `step.logic_params_count` to determine if resource is needed.

**Tool Creation**: Use the `@tool` decorator to create tools from functions. Type hints are automatically converted to JSON Schema for OpenAI function calling.

```python
from lib.tooling import tool

@tool
def my_tool(query: str, limit: int = 5) -> str:
    """Tool description for the LLM."""
    return result
```

### Agent Tools (Part 2)

Students implement three tools:
1. `retrieve_game` - Query ChromaDB vector database for game information
2. `evaluate_retrieval` - Use LLM-as-judge to assess retrieval quality
3. `game_web_search` - Tavily web search for external information

### Data

`starter/games/` contains 15 JSON files with video game metadata (Name, Platform, Genre, Publisher, Description, YearOfRelease) used to populate the vector database.

## Dependencies

- Python 3.11+
- chromadb (vector storage)
- openai (GPT-4o-mini)
- tavily-python (web search)
- pydantic (data validation)
