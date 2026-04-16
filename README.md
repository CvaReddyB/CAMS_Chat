# CAMS Chat - LangGraph Voice Assistant

A Financial Voice Assistant built with LangGraph, combining speech recognition, natural language processing, and language models to provide conversational AI for financial applications.

## Features

- **LLM Integration**: OpenAI language models for intelligent responses
- **Workflow Orchestration**: LangGraph for complex conversation workflows
- **Vector Search**: Qdrant integration for semantic search capabilities
- **Jupyter Integration**: Full Jupyter/JupyterLab notebook support for development

## Installation

1. Clone the repository
2. Create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Set up environment variables:
   Create a `.env` file in the project root with:
   ```
   OPENAI_API_KEY=your_openai_key
   ```

## Usage

Open the Jupyter notebook to get started:
```bash
jupyter notebook CAMS_Chat_LangGraph.ipynb
```

## Project Structure

- `CAMS_Chat_LangGraph.ipynb` - Main notebook containing the voice assistant implementation
- `requirements.txt` - Python package dependencies
- `.env` - Environment variables (create locally, not committed)

## Technologies

- **Framework**: LangGraph, LangChain
- **LLM**: OpenAI
- **Speech**: Deepgram
- **Vector DB**: Qdrant
- **Audio**: Librosa, soundfile, sounddevice
- **Data**: NumPy, Pandas, SciKit-Learn
- **Notebook**: Jupyter, JupyterLab

## Requirements

- Python 3.8+
- OpenAI API key
- Deepgram API key (optional, for advanced speech features)

## Development

For development and testing, ensure all packages in `requirements.txt` are installed. The project uses Jupyter notebooks for interactive development.

