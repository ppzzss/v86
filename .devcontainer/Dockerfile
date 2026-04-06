FROM node:20-alpine

# 安装编译工具（Alpine 包管理器）
RUN apk add --no-cache \
    nasm build-base clang curl git rustup wasm-tools

ENV PATH="/root/.cargo/bin:${PATH}"
