# AMD AI Developer Projects

A collection of Jupyter notebooks demonstrating AI development projects optimized for AMD GPUs, covering various aspects of modern AI including transformers, diffusion models, multi-agent systems, and inference optimization.

## Notebooks

### Core AI Projects
- **AI Agents with MCP and Open-Source Inference.ipynb**: Demonstrates building AI agents using Model Context Protocol (MCP) with open-source inference servers
- **chatbit_with_amd_gpu.ipynb**: Interactive chatbot implementation running on AMD MI300 GPU using vLLM
- **Design to Deployment Multi-Agent Systems.ipynb**: Complete multi-agent system design and deployment with burger and pizza ordering agents
- **transformers_and_diffusion_with_hugging_face.ipynb**: Deep dive into transformer architectures and diffusion models using Hugging Face

### Diffusion Models
- **Diffuser Models/image Generator.ipynb**: Image generation using diffusion models (Qwen-Image)
- **Diffuser Models/video Generator.ipynb**: Video generation setup using ComfyUI and Wan models

## Prerequisites

- Python 3.8+
- AMD GPU (MI300 recommended for optimal performance)
- CUDA-compatible drivers
- Ollama (for local model serving)
- Node.js (for some MCP servers)

## Installation

1. Clone this repository:
```bash
git clone <repository-url>
cd AMD-AI-Developer-Projects
```

2. Install Python dependencies:
```bash
pip install -r requirements.txt
```

3. For video generation notebook:
```bash
# Install ComfyUI and dependencies as shown in the notebook
```

## Hardware Requirements

- **Recommended**: AMD MI300 GPU with sufficient VRAM
- **Minimum**: Any CUDA-compatible GPU
- **CPU**: Fallback support for CPU-only execution

## Usage

Each notebook contains:
- Setup instructions
- Code examples
- Interactive demonstrations
- Performance optimization tips

Start with the notebooks in order for a progressive learning experience.

## Key Technologies

- **vLLM**: High-performance inference engine
- **Transformers**: Hugging Face transformer models
- **Diffusers**: Diffusion model implementations
- **CrewAI**: Multi-agent framework
- **Ollama**: Local model serving
- **ComfyUI**: Node-based AI workflow interface

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## License

[Add appropriate license information]

## Acknowledgments

- AMD for GPU optimizations
- Hugging Face for model hosting
- Open-source AI community