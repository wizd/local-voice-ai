FROM nvidia/cuda:12.3.2-cudnn9-runtime-ubuntu22.04

# 安装 Python 3.10、pip 以及构建依赖（满足 vox-box GPU 版本依赖）
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
    python3.10 python3-pip python3.10-venv \
    build-essential git ca-certificates && \
    ln -sf /usr/bin/python3.10 /usr/local/bin/python && \
    python -m pip install --upgrade pip && \
    rm -rf /var/lib/apt/lists/*

RUN pip install --no-cache-dir vox-box

WORKDIR /app

# 默认数据目录，可通过 DATA_DIR 覆盖
ENV DATA_DIR=/data

# 让容器在支持的节点上默认看见所有 GPU
ENV NVIDIA_VISIBLE_DEVICES=all
ENV NVIDIA_DRIVER_CAPABILITIES=compute,utility

CMD ["sh", "-c", "vox-box start --huggingface-repo-id ${VOXBOX_HF_REPO_ID:-Systran/faster-whisper-small} --data-dir ${DATA_DIR}"]
