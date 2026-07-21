# Comprehensive AI & NLP Project Portfolio 🚀

A consolidated repository featuring multiple advanced Artificial Intelligence, Natural Language Processing (NLP), Computer Vision, and Web Scraping projects built with Python and modern AI frameworks.

---

## 📂 Project 1: Guess the Song Game Bot (RAG Pipeline)
An interactive Tamil music trivia game powered by Generative AI. This project implements a **Retrieval-Augmented Generation (RAG)** pipeline to provide accurate, context-aware song trivia while maintaining strict game logic via a deterministic state machine.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anublossom/-Guess_the_song_game_bot/blob/main/Guess_the_song.ipynb)

### 🏗️ How this project functions as a RAG Pipeline
* **Retrieval Layer:** ChromaDB is used as a vector store to house lyric data[cite: 1]. Instead of relying on an LLM's limited memory, the system queries this database to fetch the exact, authentic next line of a song, preventing hallucinations[cite: 1].
* **Augmentation Layer:** The "Command Intercept Layer" acts as deterministic augmentation[cite: 1]. Before sending data to the LLM, the system injects specific, accurate lyric lines retrieved from the database into the system prompt[cite: 1].
* **Generation Layer:** The Llama-3.1-8b-instant LLM acts as the generator[cite: 1]. It receives the augmented context (the retrieved lyric line) and generates a creative, witty response for the user while remaining bound by strict "Negative Constraints" defined in the prompt[cite: 1].

### 🛠️ Technical Stack: Guess the Song
| Category | Component | Purpose |
| :--- | :--- | :--- |
| **Languages** | Python | The primary programming language used for the entire application logic.
| **Data Scraping** | Cloudscraper | Used to bypass Cloudflare firewalls during API requests.
| **Data APIs** | LRCLIB API | The external source used to harvest song lyrics.
| **Data Processing** | Pandas | Used for data manipulation, cleaning, and creating the CSV database.
| **Data Processing** | Regex (re) | Used for text cleaning, stripping non-Latin scripts, and removing speaker tags.
| **LLM / AI Model** | Llama-3.1-8b-instant | The LLM brain used via the Groq API to generate clues and chat with the user.
| **LLM Provider** | Groq Cloud API | The high-speed inference engine hosting the LLM.
| **Embeddings** | intfloat/multilingual-e5-base | The model used to convert lyrics into mathematical vector coordinates.
| **Vector Search** | ChromaDB | The persistent local storage used as a vector database for song context retrieval.
| **Orchestration** | LangGraph | Used for managing the state-machine flow of the game nodes and edges.
| **Orchestration** | LangChain | The framework used to interface with the Groq LLM and manage prompts.
| **Architecture** | Deterministic State-Machine | A rigid logic loop that controls game rules and prevents AI hallucinations.
| **Concepts** | Vector Embeddings | Mathematical arrays capturing the semantic meaning of lyric text.
| **Concepts** | Prompt Engineering | The technique of using system instructions to enforce negative constraints and persona.
| **Concepts** | Few-Shot Prompting | Providing contextual examples within prompts to guide AI output.

---

## 🎨 Project 2: Stable Diffusion XL Character Generator
A generative computer vision script utilizing state-of-the-art diffusion pipelines to produce cinematic, highly-detailed thematic character art with seed consistency.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1Hc4PCTpDClkkjqgVjLI0Ww147sfsriAv)

### 🛠️ Technical Stack: Diffusion Pipeline
| Category | Component | Purpose |
| :--- | :--- | :--- |
| **Languages** | Python | The primary programming language used for script execution and pipeline setup.
| **Development** | Google Colab | Cloud-hosted Jupyter environment for executing the diffusion script.
| **Libraries** | Diffusers (`diffusers`) | Hugging Face library used for loading and running pre-trained diffusion pipelines.
| **Libraries** | Transformers (`transformers`) | Ecosystem used for managing model configurations and underlying components.
| **Libraries** | Accelerate (`accelerate`) | Optimizes hardware utilization and multi-device deployment.
| **Libraries** | Safetensors (`safetensors`) | Secure and fast format for loading model weights.
| **Libraries** | Torch / PyTorch (`torch`) | Deep learning framework managing tensors, devices, and generation seeds.
| **Libraries** | Pillow (`PIL`) | Python Imaging Library used for handling, saving, and displaying images.
| **AI Model** | Stable Diffusion XL Base 1.0 | The core generative text-to-image foundation model used to produce high-resolution visuals.
| **Optimization** | CUDA / CPU Detection | Dynamically assigns processing workload to a GPU if available, or falls back to CPU.
| **Precision Tuning** | FP16 / FP32 | Sets data types for model weights to optimize memory consumption and inference speed.
| **Reproducibility** | Torch Generator | Manages random seed initialization (`manual_seed`) to maintain character consistency across prompts.
| **Control** | Negative Prompting | Restricts unwanted visual artifacts (e.g., blurry, low quality, extra limbs) from output.

---

## 🕷️ Project 3: Automated Web Scraping Pipeline
A robust web scraping engine designed to harvest, clean, parse, and structure lyrics and metadata from complex web pages.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1oJRw4VTZaG2V-SQsEfHQ5fFJAdeWLqqu)

### 🛠️ Technical Stack: Web Scraping
| Category | Component | Purpose |
| :--- | :--- | :--- |
| **Languages** | Python | The primary language used for building the scraping script.
| **Development** | Google Colab | Cloud development environment.
| **Web Requests** | Requests (`requests`) | Sends HTTP GET requests to fetch webpage source code.
| **HTML Parsing** | BeautifulSoup (`bs4`) | Parses HTML documents to navigate and search the DOM tree.
| **Parser Engine** | lxml (`lxml`) | High-performance HTML/XML parser backend used by BeautifulSoup.
| **Data Processing** | Pandas (`pandas`) | Structures scraped data into dataframes for structural review.
| **Data Processing** | Regex (`re`) | Handles string manipulations, character filtering, and text normalization.
| **Randomization** | Random (`random`) | Selects random lyric lines or manages randomized index offsets.
| **Data Export** | JSON (`json`) | Serializes structured dictionaries into local `.json` files.

---

## 🤖 Project 4: 3-Agent LangChain Multi-Agent RAG System
An advanced multi-agent orchestrator implementing specialized modular roles (Retriever, Research, and Summary agents) over a vector store index.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1q7dAHARtIW5mvjMrvVA8AxjEbNtFmGX_)

### 🛠️ Technical Stack: Multi-Agent RAG
| Category | Component | Purpose |
| :--- | :--- | :--- |
| **Languages** | Python | Core programming language for the multi-agent framework.
| **Frameworks** | LangChain Core / Community | Core orchestration framework for handling prompts, document loaders, and chains.
| **Frameworks** | LangGraph | Manages agentic graph workflows and node-to-edge execution routes.
| **Embeddings Lib** | Sentence-Transformers | Framework for running text embedding models.
| **Embeddings Model** | `sentence-transformers/all-MiniLM-L6-v2` | Converts textual data into dense vector representations.
| **Vector Database** | FAISS (`faiss-cpu`) | Facebook AI Similarity Search library used for efficient vector indexing and retrieval.
| **Text Processing** | RecursiveCharacterTextSplitter | Splits large documents into manageable overlapping chunks for vector ingestion.
| **LLM Inference** | Google Flan-T5 (`google/flan-t5-base`) | Encoder-decoder model used as the language generation backbone for the agents.
| **Pipelines** | Hugging Face Pipeline | Wraps models for specific tasks like text generation.
| **Output Parsing** | StrOutputParser | Cleans and extracts raw string outputs from LLM response objects.
| **Architecture** | Multi-Agent RAG System | Combines specialized roles to process queries sequentially.

---

## 🚀 How to Run Any Project
1. Click the respective **"Open in Colab"** badge above to launch the code directly in your browser.
2. Execute the notebook cells sequentially to initialize dependencies, load models, and run outputs.

## 📄 License
This project is licensed under the MIT License.
