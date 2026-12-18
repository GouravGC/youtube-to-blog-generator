# 🎬 YouTube to Blog Generator

An AI-powered multi-agent application that transforms YouTube videos into concise, structured technical blog posts using **CrewAI, OpenRouter, and Python**.

Submit a YouTube video URL, retrieve its available transcript, and let two specialized AI agents collaborate to research the content and generate a structured technical blog.

## 🚀 Live Application

**Try it here:**  
https://youtube-to-blog-generator-latest.onrender.com/

| Component | Technology |
|---|---|
| Application Interface | Basic web interface |
| Application Logic | Python |
| Agent Framework | CrewAI |
| LLM Gateway | OpenRouter |
| Hosting & Deployment | Render |
| Containerization | Docker |
| Container Registry | GitHub Container Registry (GHCR) |
| CI/CD Automation | GitHub Actions |

## ✨ Features

- **YouTube Transcript Extraction:** Retrieves available video captions using `youtube-transcript-api`, without requiring a YouTube API key or local transcription model.
- **Multi-Agent AI Workflow:** Two specialized CrewAI agents collaborate to generate technical blog content.
- **Researcher Agent:** Analyzes transcripts, extracts important concepts, and prepares structured research notes.
- **Writer Agent:** Converts research notes into concise, structured Markdown blog content.
- **OpenRouter Integration:** Uses OpenRouter for LLM access and model inference.
- **Blog Generation:** Produces structured technical blog content from extracted video transcripts.
- **TXT Export:** Supports downloading generated blog content as a text file.
- **Execution Tracing:** Supports LangSmith tracing for observing agent and workflow execution.
- **Dockerized Deployment:** Packages the application into a Docker container.
- **Automated CI/CD:** GitHub Actions builds and pushes Docker images to GHCR and triggers deployment on Render.

## 🏗️ System Architecture

```text
                         User
                           |
                           v
                  Application Interface
                           |
                           v
                  YouTube URL Validation
                           |
                           v
                   Transcript Extraction
                    (YouTube Captions)
                           |
                           v
                     CrewAI Workflow
                           |
                  +--------+--------+
                  |                 |
                  v                 |
             Researcher Agent      |
                  |                 |
                  v                 |
              Research Notes        |
                  |                 |
                  v                 |
               Writer Agent         |
                  |                 |
                  v                 |
              Generated Blog
                  |
                  v
                TXT Export


                 CI/CD Architecture

                  GitHub Repository
                           |
                           v
                  GitHub Actions
                           |
                           v
                    Docker Build
                           |
                           v
                  GitHub Container
                     Registry
                       (GHCR)
                           |
                           v
                   Render Deployment
                           |
                           v
                  Live Application
```

## 🤖 AI Agents

| Agent | Responsibility |
|---|---|
| YouTube Video Researcher | Extracts key concepts, explanations, examples, and technical details from the transcript. |
| Professional Technical Blog Writer | Converts research findings into a concise, structured technical blog. |

The agents operate sequentially. The researcher prepares structured notes first, and the writer uses those notes as its factual source.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python 3.11 |
| Agent Framework | CrewAI |
| LLM Gateway | OpenRouter |
| Transcript Extraction | youtube-transcript-api |
| Observability | LangSmith |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| Container Registry | GitHub Container Registry |
| Cloud Deployment | Render |

## 📁 Project Structure

```text
youtube-to-blog-generator/
│
├── .github/
│   └── workflows/
│       └── deploy.yml
│
├── agents.py
├── app.py
├── crew.py
├── tasks.py
├── tools.py
│
├── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
```

## ⚙️ Local Setup

### 1. Clone the repository

```bash
git clone https://github.com/GouravGC/youtube-to-blog-generator.git
cd youtube-to-blog-generator
```

### 2. Create and activate a Conda environment

```bash
conda create -n agentic_ai python=3.11.10 -y
conda activate agentic_ai
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root:

```env
OPENROUTER_API_KEY=your_openrouter_api_key

# Optional: LangSmith observability
LANGCHAIN_API_KEY=your_langsmith_api_key
LANGCHAIN_TRACING_V2=true
LANGCHAIN_PROJECT=youtube-blog-agentops

LANGSMITH_TRACING=true
LANGSMITH_PROJECT=youtube-blog-agentops

# CrewAI native tracing
CREWAI_TRACING_ENABLED=true
```

Never commit your `.env` file or expose API keys in source code.

### 5. Run the application

Run the Python application using the actual entry point and startup command configured in the project.

## 🐳 Docker

The application is containerized using Docker.

### Build the image

```bash
docker build -t youtube-to-blog-generator .
```

### Run the container

```bash
docker run --env-file .env -p YOUR_PORT:YOUR_PORT youtube-to-blog-generator
```

Use the port and startup configuration defined in the Dockerfile and application deployment settings.

## 🔄 CI/CD Pipeline

The project implements an automated CI/CD workflow using **GitHub Actions, Docker, GHCR, and Render**.

### Deployment Workflow

1. A push to the `main` branch or manual workflow execution triggers GitHub Actions.
2. GitHub Actions checks out the repository.
3. The workflow builds the Docker image.
4. GitHub Actions authenticates with GitHub Container Registry.
5. The Docker image is published to GHCR.
6. The workflow triggers the Render deployment hook.
7. Render deploys the updated container image.

### Required GitHub Repository Secret

```text
RENDER_DEPLOY_HOOK_URL
```

The Render service must be configured to use the published GHCR image.

This pipeline automates container building, image publishing, and application deployment.

## 🔍 Observability

LangSmith tracing is integrated to help inspect workflow execution, including:

- Transcript extraction.
- Researcher agent execution.
- Writer agent execution.
- Final workflow output.

LangSmith tracing requires valid credentials and enabled tracing configuration.

CrewAI native tracing can also be configured independently:

```env
CREWAI_TRACING_ENABLED=true
```

## ⚠️ Current Limitations

- Transcript extraction depends on captions being available and accessible from the execution environment.
- Some cloud hosting IP addresses may be restricted by YouTube, causing transcript retrieval failures.
- Very long transcripts are currently limited to the first 60,000 characters supplied to the AI workflow.
- OpenRouter model availability and rate limits depend on the selected model and provider routing.

## 🔮 Future Improvements

- Implement chunk-based processing for long transcripts.
- Aggregate research findings across transcript sections.
- Introduce configurable LLM model selection.
- Improve token-count validation and blog refinement.
- Support additional export formats.
- Expand workflow observability and error handling.
- Improve transcript retrieval reliability across deployment environments.

## 👨‍💻 Author

**Gourav Chhatwani**

- GitHub: https://github.com/GouravGC
- Live Application: https://youtube-to-blog-generator-latest.onrender.com/

---

Built with Python, CrewAI, and OpenRouter.  
Containerized using Docker and deployed on Render through an automated GitHub Actions CI/CD pipeline.
