# Deploying an Open-Source VLM as a GPT Model Replacement

Here, we explain how to deploy an open-source VLM behind an OpenAI-compatible endpoint for MobileForge. Confirm that the served model and selected MobileForge adapter support the number of screenshots required by the task, and use `--mode exec` for an execution-only smoke test.

## Setup

Run the setup script to initialize the environment and install necessary dependencies:

```bash
chmod +x ./setup.sh
./setup.sh
```

## Deploy

The commands below illustrate the serving interface. For MobileForge, deploy a model compatible with a current agent adapter; more models can be found on [this page](https://github.com/modelscope/swift/blob/main/docs/source_en/LLM/Supported-models-datasets.md#mllm).

```bash
# glm4v-9b-chat
conda activate swift
CUDA_VISIBLE_DEVICES=0 swift deploy --model_type glm4v-9b-chat --host '0.0.0.0' --port 7001


# internlm-xcomposer2-7b-chat
conda activate swift
CUDA_VISIBLE_DEVICES=0 swift deploy --model_type internlm-xcomposer2-7b-chat --host '0.0.0.0' --port 7001


# internlm-xcomposer2_5-7b-chat
conda activate swift
CUDA_VISIBLE_DEVICES=0 swift deploy --model_type internlm-xcomposer2_5-7b-chat --host '0.0.0.0' --port 7001


# minicpm-v-v2_6-chat
conda activate swift
CUDA_VISIBLE_DEVICES=0 swift deploy --model_type minicpm-v-v2_6-chat --host '0.0.0.0' --port 7001


# qwen-vl-chat
conda activate swift
CUDA_VISIBLE_DEVICES=0 swift deploy --model_type qwen-vl-chat --host '0.0.0.0' --port 7001

```

#### Test

```bash
curl http://localhost:7001/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "glm4v-9b-chat",
    "messages": [
      {
        "role": "user",
        "content": [
          {
            "type": "text",
            "text": "What is in this image?"
          },
          {
            "type": "image_url",
            "image_url": {
              "url": "https://modelscope-open.oss-cn-hangzhou.aliyuncs.com/images/rose.jpg"
            }
          }
        ]
      }
    ],
    "max_tokens": 300
  }
```

## Usage

1. From the MobileForge repository, run `cd rollout`, copy `config.yaml.example` to `config.yaml`, and copy `.env.example` to `.env`.
2. Deploy a model compatible with the selected MobileForge adapter. For example, `--agents Qwen3VL` requires a Qwen3-VL-compatible model; set `QWEN_BASE_URL` to `"http://localhost:7001/v1"` and `QWEN_MODEL` to that server's exact model ID in `rollout/config.yaml`.
3. In `rollout/.env`, set `OPENAI_API_KEY` and the adapter-specific key (`QWEN_API_KEY` for Qwen3VL). An unauthenticated local endpoint may use a non-secret value such as `local` when the client requires a non-empty key.
4. From `rollout/`, run `python run.py --agents Qwen3VL --task_id <task-id> --mode exec --session_id self-hosted-test`, replacing the agent and task ID with entries configured in `config.yaml` and `DATASET_PATH`.
