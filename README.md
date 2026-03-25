# 🐳 n8n Ollama Docker Automation

This project provides a fully Dockerized setup for running [n8n](https://n8n.io/) (a workflow automation tool) alongside [Ollama](https://ollama.ai/) (for running large language models locally). This allows you to create powerful AI-driven automations and workflows without relying on external cloud LLM providers, ensuring privacy and cost efficiency.

## ✨ Features

*   **Dockerized Setup**: Easily deploy n8n and Ollama with a single `docker compose up` command.
*   **Local LLMs**: Leverage Ollama to run a variety of open-source large language models (LLMs) locally on your system.
*   **Workflow Automation**: Use n8n's intuitive visual editor to build complex automations, integrating local LLMs with various services.
*   **Privacy-Focused**: Keep your data and LLM interactions private within your own infrastructure.
*   **Ready-to-Use**: Pre-configured `docker-compose.yml` and detailed instructions for quick deployment.

## 🚀 Getting Started

Follow these steps to get your n8n and Ollama automation up and running quickly.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Docker**: [Install Docker Desktop](https://www.docker.com/products/docker-desktop/) or Docker Engine.
*   **`git`**: For cloning this repository.

### Installation

1.  **Clone the Repository**:

    ```bash
    git clone https://github.com/tonyc973/n8n-ollama-docker-automation.git
    cd n8n-ollama-docker-automation
    ```

2.  **Configure Environment Variables**:

    Copy the example environment file and edit it with your desired settings for n8n.

    ```bash
    cp .env.example .env
    ```

    Edit the newly created `.env` file:

    ```ini
    # .env
    N8N_WEBHOOK_URL=http://localhost:5678/
    N8N_USERNAME=your_n8n_username # REQUIRED: Set a strong username
    N8N_PASSWORD=your_n8n_password # REQUIRED: Set a strong password
    ```

    **Important**: For production environments, consider using a different `N8N_WEBHOOK_URL` (e.g., your domain) and configure SSL.

3.  **Start the Services**:

    Bring up n8n and Ollama using Docker Compose:

    ```bash
    docker compose up -d
    ```

    This command will download the necessary Docker images and start the containers in the background.
    The first run might take some time as Ollama downloads its base image.

### Using Ollama with n8n

1.  **Access Ollama**: Ollama will be running on `http://localhost:11434`.

2.  **Download an LLM (in Ollama container)**:

    You need to pull at least one language model to use with Ollama. For example, to pull Llama 2:

    ```bash
    docker exec -it n8n-ollama-docker-automation-ollama-1 ollama run llama2
    # Or to pull an image without running:
    docker exec -it n8n-ollama-docker-automation-ollama-1 ollama pull llama2
    ```
    Replace `llama2` with any other model name available on [Ollama Models](https://ollama.ai/library).

3.  **Access n8n**: Open your web browser and navigate to `http://localhost:5678`.

    Log in with the `N8N_USERNAME` and `N8N_PASSWORD` you set in your `.env` file.

4.  **Create an n8n Workflow**: In n8n, you can now use the "Ollama" node to interact with your local LLMs.

    *   Add an "Ollama" node to your workflow.
    *   Configure it to connect to the Ollama service (which is reachable at `http://ollama:11434` from within the n8n container, or `http://localhost:11434` if n8n is not in Docker).
    *   Select the model you downloaded (e.g., `llama2`) and configure your LLM task.

## 🛑 Stopping the Services

To stop and remove the containers, networks, and volumes created by `docker compose up -d`:

```bash
docker compose down
```

If you want to remove anonymous volumes (like those used for n8n and Ollama data, if not explicitly named):

```bash
docker compose down -v
```

## 🤝 Contributing

Feel free to fork this repository, open issues, or submit pull requests. Any contributions to improve the project are welcome!

## 📄 License

This project is licensed under the MIT License - see the `LICENSE` file for details.
