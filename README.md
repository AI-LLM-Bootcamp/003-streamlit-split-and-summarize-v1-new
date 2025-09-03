# Streamlit Split and Summarize - Modern Version

A modernized version of the Streamlit text splitting and summarization application using the latest versions of Python 3.13.3, Poetry 2.1.4, Streamlit 1.49+, and LangChain 0.3+ modular architecture.

## Features

- Upload and process text files up to 20,000 words
- Intelligent text splitting with customizable chunk sizes
- AI-powered summarization using map-reduce strategy
- Clean, intuitive file upload interface
- Automatic word count validation and limits
- Modern dependency stack for better performance and security

## Requirements

- Python 3.13.3 or higher
- Poetry 2.1.4 or higher

## Installation

1. Navigate to the project directory:
```bash
cd 003-streamlit-split-and-summarize-v1-new
```

2. Install dependencies:
```bash
poetry-2.1.4 install
```

## Usage

1. Start the Streamlit application:
```bash
poetry-2.1.4 run streamlit run main.py
```

2. Open your browser to the displayed URL (typically http://localhost:8501)

3. Enter your OpenAI API key in the designated field

4. Upload a text file (.txt format) containing the text you want to summarize

5. Get your professionally generated summary using AI-powered map-reduce summarization!

## Technical Details

### Text Processing
- **File limit**: 20,000 words maximum
- **Chunk size**: 5,000 characters per chunk
- **Chunk overlap**: 350 characters for context preservation
- **Splitting strategy**: Recursive character splitting with paragraph and line breaks

### Summarization
- **Chain type**: Map-reduce for handling long documents
- **LLM**: OpenAI with temperature=0 for consistent results
- **Processing**: Each chunk is summarized individually, then combined

## Migration from Old Version

This version maintains identical functionality to the old version while using modern dependencies. See `migration_documentation.ipynb` for detailed information about the complex migration process.

## Key Modernizations

- **Python 3.13.3**: Latest Python version with performance improvements
- **Poetry 2.1.4**: Modern dependency management with PEP 621 compliance
- **Modular LangChain**: Split into specialized packages for better maintainability
  - `langchain-core`: Core functionality and PromptTemplate
  - `langchain-text-splitters`: Text splitting utilities
  - `langchain`: Chains and complex operations
  - `langchain-openai`: OpenAI integration
- **Streamlit 1.49+**: Latest Streamlit features available

## Code Changes Summary

Only **4 lines** of code changed from the original version:
1. Import: `from langchain import PromptTemplate` → `from langchain_core.prompts import PromptTemplate`
2. Import: `from langchain.text_splitter import RecursiveCharacterTextSplitter` → `from langchain_text_splitters import RecursiveCharacterTextSplitter`
3. Chain call: `summarize_chain.run(documents)` → `summarize_chain.invoke({"input_documents": documents})`
4. Output: `summary_output` → `summary_output["output_text"]`

## Dependencies

The app now uses 5 separate LangChain packages for optimal modularity:
- `langchain>=0.3.0` - Core chains and complex operations
- `langchain-core>=0.3.0` - Fundamental LangChain components
- `langchain-text-splitters>=0.3.0` - Text processing utilities
- `langchain-openai>=0.2.0` - OpenAI model integration
- `streamlit>=1.49.0` - Modern web interface framework