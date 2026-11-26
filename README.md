# My First Project & Python Scripts

A personal sandbox repository for learning Python, prototyping ideas, and experimenting with the Google GenAI SDK and Gemini models.

## What's Inside

* **API Experiments:** Test prompts, model responses, and SDK quickstarts using `google-genai`.
* **Notebooks & Snippets:** Small scripts and Google Colab (`.ipynb`) experiments used for testing ideas before moving them into full applications.

## Prerequisites

* Python 3.9 or higher (or a Google Colab environment)
* A Gemini API key from [Google AI Studio](https://google.com)

## Setup & Usage

### Option 1: Running in Google Colab (Recommended for Quick Tests)
1. Open the `.ipynb` notebook in Google Colab.
2. Open the **Secrets** panel (the key icon in the left sidebar) and add a new secret named `GEMINI_API_KEY`.
3. Toggle **Notebook access** on for `GEMINI_API_KEY`.
4. Run the code cells using the **Play** button.

### Option 2: Running Locally
1. **Install the Google GenAI SDK:**
   ```bash
   pip install google-genai
   ```

2. **Set your API key as an environment variable:**
   * **Mac/Linux:**
     ```bash
     export GEMINI_API_KEY="your_api_key_here"
     ```
   * **Windows (Command Prompt):**
     ```cmd
     set GEMINI_API_KEY="your_api_key_here"
     ```

3. **Run a script:**
   ```bash
   python script_name.py
   ```

## Security Note

Never hardcode or commit your `GEMINI_API_KEY` directly into any script or notebook in this repository.
