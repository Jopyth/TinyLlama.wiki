## Setup Training Environment

This guide was created to complement to official instructions from [TinyLLama Pretrain Instructions](https://github.com/jzhang38/TinyLlama/blob/main/PRETRAIN.md) for setting up everything within conda and for utilizing BITorch package and engine later on.

0. Set workspace dir (use an absolute path!):
```bash
export LLM_WORKSPACE="/mnt/cache/data/joseph/workspace/llama-training"
mkdir -p "$LLM_WORKSPACE" && cd "$LLM_WORKSPACE"
```
1. Create Environment for Python 3.9 and activate it:
```bash
conda create -y --prefix ./conda-envs/bitorch-llm-training python=3.9
conda activate ./conda-envs/bitorch-llm-training
```
2. Install CUDA
```bash
conda install -y -c "nvidia/label/cuda-11.8.0" cuda-toolkit
```
3. Download customized (**todo**) Torch 2.1.0 (it allows gradients on INT tensors, built for Python 3.9 and CUDA 11.8) and install it with pip:
```bash
pip install torch-2.1.0-cp39-cp39-linux_x86_64.whl
```
4. Set environment variables for the following steps:
```bash
export CUDA_HOME="$LLM_WORKSPACE/conda-envs/bitorch-llm-training"
# use gcc 11
export CC=gcc-11 CPP=g++-11 CXX=g++-11
```
5. Install xformers from source (at some point it may become available as prebuilt for torch 2.1.0+, [check here](https://github.com/facebookresearch/xformers#installing-xformers)):
```bash
pip uninstall ninja -y && pip install ninja -U
pip install -v -U git+https://github.com/facebookresearch/xformers.git@main#egg=xformers
```
6. Install Flash Attention 2
```bash
git clone https://github.com/Dao-AILab/flash-attention
cd flash-attention
pip install packaging
python setup.py install
cd csrc/rotary && pip install .
cd ../layer_norm && pip install .
cd ../xentropy && pip install .
cd ../..
# to clean up disk space, you can use the following
rm -rf flash-attention
```
7. Install further dependencies:
```bash
pip install -r requirements.txt zstandard
```

## "Pinned" Version

Since many requirements here were installed from git or built, here is a list of versions that could be the outcome, to help diagnose any issues that might arise in the future:

<details>
  <summary>Show all package versions</summary>

```
$ pip freeze
dropout-layer-norm @ file:///path/to/flash-attention/csrc/layer_norm
einops==0.7.0
filelock==3.12.4
flash-attn==2.2.3.post2
fsspec==2023.9.2
Jinja2==3.1.2
MarkupSafe==2.1.3
mpmath==1.3.0
networkx==3.2
ninja==1.11.1.1
numpy==1.26.1
packaging==23.2
rotary-emb @ file:///path/to/flash-attention/csrc/rotary
sympy==1.12
torch @ file:///path/to/torch-2.1.0-cp39-cp39-linux_x86_64.whl#sha256=fb6e26df0f32824d2b2eb1d23f9f074cd9c825969cb1097d6d48a3f2c14cdfe9
typing_extensions==4.8.0
xentropy-cuda-lib @ file:///path/to/flash-attention/csrc/xentropy
xformers @ git+https://github.com/facebookresearch/xformers.git@de59cfc23bc42b42f90b95258a38477ce6a9c38b
$ python --version
Python 3.9.18
$ nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2022 NVIDIA Corporation
Built on Wed_Sep_21_10:33:58_PDT_2022
Cuda compilation tools, release 11.8, V11.8.89
Build cuda_11.8.r11.8/compiler.31833905_0
```

</details>