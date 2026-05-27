# LangGraph Notebooks

A collection of Jupyter notebooks exploring **LangGraph** — building stateful, multi-step AI agents and graphs using LangChain and LangGraph.

## What's Inside

Each notebook focuses on a specific concept, building progressively from the basics.

| Notebook | Description | Open |
|----------|-------------|------|
| [1_First_Graph.ipynb](./1_First_Graph.ipynb) | Build your first StateGraph — define schema, nodes, edges, compile and run | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/senthilece01/langgraph_notebooks/blob/main/1_First_Graph.ipynb) |

> More notebooks coming soon.

## Concepts Covered

- Defining graph schemas with `TypedDict`
- Creating node functions
- Building `StateGraph` with nodes and edges
- Compiling and running graphs
- Integrating LLMs (OpenAI, Groq) into graph nodes

## Setup

### Prerequisites

- Python 3.10+
- An OpenAI API key (or compatible LLM provider)

### Installation

```bash
# Clone the repo
git clone https://github.com/senthilece01/langgraph_notebooks.git
cd langgraph_notebooks

# Install dependencies
pip install langgraph langchain langchain-openai python-dotenv
```

### Environment Variables

Create a `.env` file in the root:

```
OPENAI_API_KEY=your_key_here
```

### Run Locally

```bash
jupyter notebook
```

Or open any notebook directly in **Google Colab** using the badge in each notebook.

## Tech Stack

- [LangGraph](https://github.com/langchain-ai/langgraph)
- [LangChain](https://github.com/langchain-ai/langchain)
- [OpenAI](https://platform.openai.com/)
- Python / Jupyter
