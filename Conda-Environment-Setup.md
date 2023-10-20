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
# downgrade to standard lightning package with optional dependencies
pip uninstall -y lightning && pip install lightning['extra']
```

## Versions

Since many requirements/packages here were installed from git or file, here is a list of versions that were the outcome, to help diagnose any issues that might arise in the future:

<details>
  <summary>Show all software versions</summary>

```
$ python --version
Python 3.9.18
$ nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2022 NVIDIA Corporation
Built on Wed_Sep_21_10:33:58_PDT_2022
Cuda compilation tools, release 11.8, V11.8.89
Build cuda_11.8.r11.8/compiler.31833905_0
$ pip freeze
(TODO Update)
```

</details>