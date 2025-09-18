# Ray vLLM Interence

Architecture of integrating Ray serve and vLLM
<img width="1920" height="922" alt="image" src="https://github.com/user-attachments/assets/4e25c077-a15d-4e8b-8187-a0ac4d3734ee" />

Ray serve provides the cluster resources that enable provisioning of model endpoint and other benefits like autoscaling
vLLM is an open source LLM inference engine that supports the following features:

  * Efficient KV cache memory management with PagedAttention
  * AWQ quantization
  * Continuous batching
  * Streaming output
  * Efficient implementation of decoding strategies (parallel decoding, beam search, etc.)
  * Multi-GPU support
  * Integration with HuggingFace

Deploying vLLM instances with Ray Serve provides the additional features:

  * Multi-server model deployment
  * Autoscaling
  * Failure recovery
A service that integrates [vLLM](https://github.com/vllm-project/vllm) with [Ray Serve](https://github.com/ray-project/ray) for fast and scalable LLM serving.

## Setup

Requirements:

 * OS: Linux
 * Python: 3.8 or higher
 * GPU: CUDA compute capability 7.0 or higher (V100, T4, A2, A16, A10, A100, H100, etc.)
 * CUDA Toolkit 12.1 and later

If you deploy on [RunPod](https://www.runpod.io/) it is recommended to use Docker image `runpod/pytorch:2.1.1-py3.10-cuda12.1.1-devel-ubuntu22.04`.

Install from Github:

    pip install git+https://github.com/asprenger/ray_vllm_inference

Install in develop mode:

    git clone https://github.com/asprenger/ray_vllm_inference
    cd ray_vllm_inference
    pip install -e .

## Usage

### Getting started

Lauch the service with a `facebook/opt-125m` model from HuggingFace:

    serve run ray_vllm_inference.vllm_serve:deployment model="facebook/opt-125m"

This command launches a local Ray cluster, downloads the model from HuggingFace and starts a Ray Serve instance on localhost port 8000.

Call the service with a simple prompt:

    curl --header "Content-Type: application/json" --data '{ "prompt":"The capital of France is ", "max_tokens":32, "temperature":0}' http://127.0.0.1:8000/generate

Note that `facebook/opt-125m` is a toy model and the output is often garbled.

See `ray_vllm_inference/protocol.py::GenerateRequest` for a list of supported request parameters.

### Use a Llama-2 model

The official Llama-2 models on HuggingFace are [gated models](https://huggingface.co/docs/hub/models-gated) that require 
access permission. To use the model you need a [HuggingFace access token](https://huggingface.co/docs/hub/security-tokens) 
with READ permission.

    export HUGGING_FACE_HUB_TOKEN={YOUR_HF_TOKEN}
    serve run ray_vllm_inference.vllm_serve:deployment model="meta-llama/Llama-2-7b-chat-hf"

This command launches a local Ray cluster and starts a Ray Serve instance that listens on localhost port 8000.

Call the service with a system prompt and a user message:

    curl --header "Content-Type: application/json" --data '{ "messages":[{"role":"system", "content":"You are an expert assistant. Always give a short reply."}, {"role":"user", "content":"What is the capital of France?"}], "max_tokens":32, "temperature":0}' http://127.0.0.1:8000/generate

### Use a Llama-2 model with AWQ quantization

[Activation-aware Weight Quantization (AWQ)](https://github.com/mit-han-lab/llm-awq) is an 4-bit quantization method for LLMs.

Launch the service with a quantized Llama-2-7b model:

    serve run ray_vllm_inference.vllm_serve:deployment model="asprenger/meta-llama-Llama-2-7b-chat-hf-gemm-w4-g128-awq" quantization="awq"

Call the service with a system prompt and a user message:

    curl --header "Content-Type: application/json" --data '{ "messages":[{"role":"system", "content":"You are an expert assistant. Always give a short reply."}, {"role":"user", "content":"What is the capital of France?"}], "max_tokens":32, "temperature":0}' http://127.0.0.1:8000/generate

### Streaming reponse

Test streaming response:

    python -m ray_vllm_inference.streaming_client --max-tokens 2048 --user-message "What can I do on a weekend trip to London?"  
