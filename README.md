## Ollama - hands on

Running Ollama locally is easy. You can run Ollama on your own machine, or in a Docker container.

### Running Ollama locally
Install Ollama on your machine by following the instructions in the [Ollama documentation](https://ollama.com/docs/installation).
Once you have Ollama installed, you can start the Ollama server by running the following command in your browser

http://localhost:11434/

### Downloading and running LLM using Ollama
$ ollama run <model_name>

### refer screenshots to know more details on LLM usage in terminal

### Quantization

### Ollama REST API
http://localhost:11434/api/version
http://localhost:11434/api/tags
http://localhost:11434/api/models
http://localhost:11434/api/containers
http://localhost:11434/api/ps - to list running containers
http://localhost:11434/api/containers/<container_id>/logs
http://localhost:11434/api/containers/<container_id>/stop
http://localhost:11434/api/containers/<container_id>/delete
http://localhost:11434/api/containers/<container_id>/exec
http://localhost:11434/api/containers/<container_id>/shell
http://localhost:11434/api/containers/<container_id>/stats
http://localhost:11434/api/containers/<container_id>/restart
http://localhost:11434/api/containers/<container_id>/pause
http://localhost:11434/api/containers/<container_id>/unpause
http://localhost:11434/api/containers/<container_id>/update
http://localhost:11434/api/containers/<container_id>/rename
http://localhost:11434/api/containers/<container_id>/copy
http://localhost:11434/api/containers/<container_id>/export
http://localhost:11434/api/containers/<container_id>/import
http://localhost:11434/api/containers/<container_id>/commit
http://localhost:11434/api/containers/<container_id>/top
http://localhost:11434/api/containers/<container_id>/attach
http://localhost:11434/api/containers/<container_id>/logs
