# ResearchMind · Multi-Agent AI Research System 🔬

ResearchMind is an automated, multi-agent AI research pipeline built with LangChain, OpenAI, and Streamlit. It leverages specialized AI agents to search the web, scrape deep content, draft comprehensive reports, and constructively critique its own work to deliver polished outputs on any given topic.

## Features ✨

The system operates via a chronological 4-step pipeline:

1. **Search Agent (🔍):** Uses the Tavily Search API to gather recent, reliable information based on your topic.
2. **Reader Agent (📄):** Parses through the search results, selects the most relevant source, and scrapes its deep text content using BeautifulSoup4.
3. **Writer Chain (✍️):** Synthesizes the initial search snippets and the deeply scraped content into a formal report (Introduction, Key Findings, Conclusion, and Sources).
4. **Critic Chain (🧐):** Reviews the generated report, scores it out of 10, identifies strengths and areas for improvement, and provides a final verdict.

## Project Structure 📁

- `app.py`: A stunning Streamlit web interface with modern UI tokens, real-time pipeline status updates, and markdown report download capabilities.
- `pipeline.py`: A terminal-based execution script outlining the chronological agent workflow.
- `agents.py`: Configuration of the `gpt-4o-mini` LLM, agent initializations, and Prompt Chains.
- `tools.py`: Tool definitions enabling the agents to perform `web_search` and `scrape_url`.
- `requirements.txt`: Core dependencies required to run the environment.

## Prerequisites ⚙️

You will need API keys for the following services:
- **OpenAI:** Used to power the underlying language models. [Get API Key](https://platform.openai.com/)
- **Tavily:** Specific search engine API built for AI agents. [Get API Key](https://tavily.com/)

## Installation 🚀

1. **Clone the repository (or navigate to the project directory):**
   ```bash
   cd Multi-agent-research-system
   ```

2. **Create a virtual environment (Optional but Recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *(Note: Ensure `streamlit` is installed if you plan on using the web interface `pip install streamlit`)*

4. **Environment Variables:**
   - Copy the `.env.example` file and rename it to `.env`.
   - Populate it with your API keys.
   ```bash
   cp .env.example .env
   ```

## Usage 💻

### 1. Web Application (Streamlit)
To run the beautiful interactive web interface:
```bash
streamlit run app.py
```

### 2. Terminal Pipeline
To run the research pipeline directly via the terminal:
```bash
python pipeline.py
```
