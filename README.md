## 📝 Resume Optimizer (Local RAG)

This project implements a **Resume Optimization tool** using **Streamlit** for the web interface and a local **Retrieval-Augmented Generation (RAG)** pipeline powered by **Ollama** and **LlamaIndex**. It allows users to upload a PDF resume, provide a job description, and receive AI-driven, specific suggestions for tailoring their resume to the target job.

-----

### ✨ Features

  * **Local AI Power:** Uses **Ollama** to run local Large Language Models (LLMs) (e.g., Gemma, Llama 3) and embedding models, ensuring **privacy** and **low latency** without relying on external APIs.
  * **RAG Pipeline:** Utilizes **LlamaIndex** to create an index from the uploaded resume, enabling the LLM to analyze the document contextually against the job description.
  * **Targeted Optimization:** Offers various optimization modes (ATS Keywords, Experience Enhancer, Skills Hierarchy, etc.) for focused feedback.
  * **PDF Preview:** Displays the uploaded resume PDF in the sidebar for easy reference.
  * **Structured Output:** Provides clear, actionable suggestions in a structured format (`Key Findings`, `Specific Improvements`, `Action Items`).
  * **Streamlit Interface:** A simple, interactive web application for a smooth user experience.

-----

### 💻 Prerequisites

To run this application, you must have the following installed and set up:

1.  **Python 3.8+**
2.  **Ollama:** Must be installed and running on your system.
      * **Download:** [ollama.com](https://ollama.com/)
      * **Ensure models are pulled:** The script defaults to `gemma3:4b` (or `gemma3:270m`) and the embedding model `nomic-embed-text`.
        ```bash
        ollama pull gemma3:4b
        ollama pull nomic-embed-text
        ```
3.  **Required Python Libraries:**

-----

### 🚀 Getting Started

#### 1\. Installation

Clone the repository and install the necessary Python packages.

```bash
# Clone the repository (assuming the code is in a file named app.py)
# git clone <your-repo-link>
# cd <your-repo-name>

# Install Python dependencies
pip install streamlit llama-index llama-index-llms-ollama llama-index-embeddings-ollama
```

#### 2\. Run Ollama

Ensure the Ollama server is running in the background. If you've installed it correctly, it should be running automatically or can be started via your system's application launcher.

#### 3\. Run the Streamlit Application

Assuming the provided Python code is saved as `app.py`:

```bash
streamlit run app.py
```

The application will open in your web browser, typically at `http://localhost:8501`.

-----

### 💡 Usage

1.  **Select Models:** In the sidebar, choose your preferred **Generative Model** (e.g., `gemma3:4b`).
2.  **Upload Resume:** Click **"Choose your resume (PDF)"** in the sidebar to upload your PDF document. A **"Resume Preview"** should appear below.
3.  **Enter Job Info:** In the main area, fill in the **"Job Title"** and paste the full **"Job Description"**.
4.  **Select Optimization:** Choose the specific **"Optimization Type"** you want (e.g., "ATS Keyword Optimizer").
5.  **Optimize:** Click the **"Optimize Resume"** button. The application will process the request using the RAG pipeline and display the structured suggestions under **"Optimization Results"**.

-----

### ⚙️ Code Structure and Technologies

| File/Function | Description | Technology/Library |
| :--- | :--- | :--- |
| `main()` | Sets up the Streamlit UI, handles file upload, session state, and user interaction. | **Streamlit** |
| `run_rag_completion()` | Core RAG logic. Initializes Ollama models, loads the resume into LlamaIndex, performs **resume analysis**, and generates **optimization suggestions** based on the prompt. | **LlamaIndex, Ollama** |
| `display_pdf_preview()` | Handles rendering of the uploaded PDF using base64 encoding for display in the sidebar. | **Streamlit, base64** |
| Dependencies | `llama_index.core`, `llama_index.llms.ollama`, `llama_index.embeddings.ollama` | **RAG/AI Framework** |
| Local AI Models | `gemma3:4b` (LLM), `nomic-embed-text` (Embedding) | **Ollama** |

-----

### 🔒 Privacy

Since the entire processing, including the RAG pipeline and LLM inference, is performed using **Ollama** on your local machine, your resume and job description data **never leave your local environment**.