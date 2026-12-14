# Maintainer: hoofcushion <2465403648@qq.com>
# Based on the AUR package llama.cpp-cuda-git (original structure)
: "${_aur_llamacpp_build_universal:=${aur_llamacpp_build_universal:-false}}"
pkgname=llama.cpp-cuda-p100-git
_pkgname="llama.cpp"
pkgver=b13253.r5.0f8f3d7b93
pkgrel=1
pkgdesc="Port of Facebook's LLaMA model in C/C++ (CUDA, optimized for NVIDIA P100 / sm_60)"
arch=(x86_64)
url='https://github.com/ggml-org/llama.cpp'
license=('MIT')
backup=('etc/conf.d/llama.cpp')
depends=(
  cuda libcublas.so libcudart.so
  glibc
  libgcc libgcc_s.so
  libgomp libgomp.so
  libstdc++ libstdc++.so
  nvidia-utils
  openssl libcrypto.so libssl.so
)
makedepends=(
  'cmake>=4.4'
  'gcc'
  'git'
  'ninja'
)
optdepends=(
  'ccache: greatly reduce package re-build time'
  'python-numpy: needed for convert_hf_to_gguf.py'
  'python-safetensors: needed for convert_hf_to_gguf.py'
  'python-sentencepiece: needed for convert_hf_to_gguf.py'
  'python-pytorch: needed for convert_hf_to_gguf.py'
  'python-transformers: needed for convert_hf_to_gguf.py'
)
provides=(
  "llama.cpp" libggml ggml ggml-cuda-git
  libggml.so libggml-base.so libggml-cpu.so libggml-cuda.so
  libllama.so libllama-common.so libmtmd.so
  libllama-server-impl.so libllama-cli-impl.so libllama-quantize-impl.so
  libllama-perplexity-impl.so libllama-fit-params-impl.so libllama-completion-impl.so
  libllama-bench-impl.so libllama-batched-bench-impl.so llama-cpp
)
conflicts=(llama.cpp-cuda-git "llama.cpp" libggml llama-cpp ggml ggml-cuda-git)
source=(
  "git+https://github.com/ggml-org/llama.cpp.git"
  llama.cpp.conf
  llama.cpp.service
)
sha256sums=('SKIP'
            '53fa70cfe40cb8a3ca432590e4f76561df0f129a31b121c9b4b34af0da7c4d87'
            'e63f80406097b53101eca107c6b8eb78e37db742a2da4034438935a551755701')
b2sums=('SKIP'
        '088e6b702e42bf1af019f69c8a85b0cd1196599e12f196e086ea1271e1800540947d1b51e3500821ec4556386f8e3c8217c0ad03570b764b85016827648939e7'
        'f2f329b71ec6de9a8afacedb69d5769e3c47c392c005ec73103b9084e8282cefe92111cf52842bc15016c496b39f2a558bedf76054316855169ad3f74aa6d7cd')

pkgver() {
  cd "${_pkgname}" || exit
  printf "%s" "$(git describe --long --tags | sed 's/\([^-]*-\)g/r\1/;s/-/./g')"
}

build() {
  # 不再 rm -rf build：保留 CMake/Ninja 缓存，只增量编译改动过的文件。
  # 若改了关键 CMake 选项（如 CUDA 架构）出现异常，手动 rm -rf build 一次即可。

  if [[ -z "${CUDACXX:-}" ]]; then
    for _cuda_candidate in /opt/cuda-12.9/bin/nvcc /opt/cuda-12.8/bin/nvcc /opt/cuda/bin/nvcc /usr/local/cuda/bin/nvcc; do
      if [[ -x "$_cuda_candidate" ]]; then
        export CUDACXX="$_cuda_candidate"
        break
      fi
    done
    if [[ -z "${CUDACXX:-}" ]]; then
      if command -v nvcc &>/dev/null; then
        export CUDACXX="$(command -v nvcc)"
      else
        echo "ERROR: nvcc not found. CUDA 12.x is required for P100 (sm_60)." >&2
        return 1
      fi
    fi
  fi
  export PATH="$(dirname "$CUDACXX"):$PATH"

  local _commit_id _build_number
  _commit_id=$(git -C "${_pkgname}" rev-parse HEAD)
  _build_number=$(git -C "${_pkgname}" rev-list --count HEAD)

  local _cmake_options=(
    -G Ninja -B build -S "${_pkgname}"
    -DCMAKE_BUILD_TYPE=Release
    -DCMAKE_INSTALL_PREFIX='/usr'
    -DBUILD_SHARED_LIBS=ON
    -DLLAMA_BUILD_SERVER=ON
    -DLLAMA_BUILD_EXAMPLES=OFF
    -DLLAMA_BUILD_TESTS=OFF
    -DLLAMA_OPENSSL=ON
    -DLLAMA_BUILD_NUMBER="${_build_number}"
    -DLLAMA_BUILD_COMMIT="${_commit_id}"
    -DGGML_CUDA=ON
    -DGGML_CUDA_NCCL=OFF
    -DGGML_UNITY_BUILD=ON
    -DCMAKE_CUDA_ARCHITECTURES=60
    -DCMAKE_CUDA_COMPILER="${CUDACXX}"
    -DCMAKE_C_COMPILER_LAUNCHER=ccache
    -DCMAKE_CXX_COMPILER_LAUNCHER=ccache
    -DCMAKE_CUDA_COMPILER_LAUNCHER=ccache
  )

  if [[ ${_aur_llamacpp_build_universal} == true ]]; then
    _cmake_options+=(-DGGML_BACKEND_DL=ON -DGGML_NATIVE=OFF -DGGML_CPU_ALL_VARIANTS=ON)
  else
    _cmake_options+=(-DGGML_BACKEND_DL=OFF -DGGML_NATIVE=ON)
  fi

  if [[ -n "${_aur_llamacpp_cmakeopts:-${aur_llamacpp_cmakeopts:-}}" ]]; then
    local _extra_cmake="${_aur_llamacpp_cmakeopts:-${aur_llamacpp_cmakeopts:-}}"
    _cmake_options+=(${_extra_cmake})
  fi

  cmake "${_cmake_options[@]}"
  cmake --build build -j"$(nproc)"
}

package() {
  DESTDIR="${pkgdir}" cmake --install build
  install -Dm644 "${_pkgname}/LICENSE" "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
  install -Dm644 "llama.cpp.conf" "${pkgdir}/etc/conf.d/llama.cpp"
  install -Dm644 "llama.cpp.service" "${pkgdir}/usr/lib/systemd/system/llama.cpp.service"
}
