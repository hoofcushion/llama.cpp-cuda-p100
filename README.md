# llama.cpp-cuda-p100

Arch Linux PKGBUILD for [llama.cpp](https://github.com/ggml-org/llama.cpp) with CUDA,
optimized for **NVIDIA P100 (sm_60 / Pascal)**.

## 关键要求：CUDA 12.x

P100 是 Pascal 架构（compute capability 6.0）。**CUDA 13 已移除对 Pascal 的支持**，
必须使用 CUDA 12.x（推荐 12.9，最后一个 12.x 版本）。

Arch 官方源的 `cuda` 包若是 13.x，请从 AUR 安装 `cuda-12.9` 或 `cuda-pascal`，
并在构建前确认 `nvcc --version` 显示 12.x。

## 依赖

- Arch Linux x86_64
- NVIDIA 驱动 + **CUDA 12.x**（非 13.x）
- `base-devel`、`git`、`cmake`、`ninja`

## 构建安装

```bash
git clone https://github.com/hoofcushion/llama.cpp-cuda-p100.git
cd llama.cpp-cuda-p100
makepkg -si
```

若 nvcc 不在默认路径，可在构建前指定：

```bash
CUDACXX=/opt/cuda-12.9/bin/nvcc makepkg -si
```

## 配置

编辑 `/etc/conf.d/llama.cpp`：

```bash
LLAMA_ARGS="-m /path/to/model.gguf --host 127.0.0.1 --port 8080 -ngl 99 -c 4096"
```

启动：

```bash
sudo systemctl enable --now llama.cpp
```

## License

PKGBUILD 以 MIT 发布。llama.cpp 上游为 MIT。

## 验证环境

- GPU: NVIDIA Tesla P100-PCIE-16GB (sm_60)
- CUDA: 12.x
- 模型: Gemma-4-12B-OBLITERATED-Q4_K_M.gguf
- 实测: 生成 ~24.9 tok/s，预填充 ~41.2 tok/s（`-ngl 99 -c 4096`）
