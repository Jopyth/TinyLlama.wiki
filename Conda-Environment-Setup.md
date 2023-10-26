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
3. [Download customized Torch 2.1.0](https://drive.google.com/drive/folders/1T22b8JhN-E3xbn3h332rI1VjqXONZeB7?usp=sharing) (it allows gradients on INT tensors, built for Python 3.9 and CUDA 11.8) and install it with pip:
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
git clone https://github.com/Dao-AILab/flash-attention  # during setting this guide up, we cloned at commit 42832575d40d1b21c43ee570549cfa395e1f6e51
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
accelerate==0.21.0
aiobotocore==2.5.4
aiohttp==3.8.6
aioitertools==0.11.0
aiosignal==1.3.1
altair==5.1.2
annotated-types==0.6.0
antlr4-python3-runtime==4.9.3
anyio==3.7.1
appdirs==1.4.4
arrow==1.3.0
async-timeout==4.0.3
attrs==23.1.0
backoff==2.2.1
beautifulsoup4==4.12.2
bitsandbytes==0.40.0
bleach==6.1.0
blessed==1.20.0
blinker==1.6.3
bokeh==3.2.2
botocore==1.31.17
cachetools==5.3.1
certifi==2023.7.22
charset-normalizer==3.3.0
click==8.1.7
contourpy==1.1.1
croniter==1.4.1
cycler==0.12.1
datasets==2.14.5
dateutils==0.6.12
deepdiff==6.6.1
dill==0.3.7
docker==6.1.3
docker-pycreds==0.4.0
docstring-parser==0.15
dropout-layer-norm @ file:///path/to/flash-attention/csrc/layer_norm
einops==0.6.1
evaluate==0.4.0
exceptiongroup==1.1.3
fastapi==0.104.0
filelock==3.12.4
flash-attn==2.2.3.post2
fonttools==4.43.1
frozenlist==1.4.0
fsspec==2023.6.0
gitdb==4.0.11
GitPython==3.1.40
h11==0.14.0
huggingface-hub==0.18.0
hydra-core==1.3.2
idna==3.4
importlib-metadata==6.8.0
importlib-resources==6.1.0
inquirer==3.1.3
itsdangerous==2.1.2
Jinja2==3.1.2
jmespath==1.0.1
joblib==1.3.2
jsonargparse==4.26.0
jsonschema==4.19.1
jsonschema-specifications==2023.7.1
kiwisolver==1.4.5
lightning==2.1.0
lightning-api-access==0.0.5
lightning-cloud==0.5.39
lightning-fabric==2.1.0
lightning-utilities==0.9.0
linkify-it-py==2.0.2
Markdown==3.5
markdown-it-py==3.0.0
MarkupSafe==2.1.3
matplotlib==3.8.0
mdit-py-plugins==0.4.0
mdurl==0.1.2
mpmath==1.3.0
multidict==6.0.4
multiprocess==0.70.15
networkx==3.2
ninja==1.11.1.1
numpy==1.26.1
omegaconf==2.3.0
ordered-set==4.1.0
packaging==23.2
pandas==2.1.1
panel==1.2.3
param==1.13.0
pathtools==0.1.2
peft==0.4.0
Pillow==10.1.0
protobuf==4.24.4
psutil==5.9.6
pyarrow==13.0.0
pydantic==2.4.2
pydantic_core==2.10.1
pydeck==0.8.1b0
pydevd-pycharm==232.8660.197
Pygments==2.16.1
PyJWT==2.8.0
pyparsing==3.1.1
python-dateutil==2.8.2
python-editor==1.0.4
python-multipart==0.0.6
pytorch-lightning==2.1.0
pytz==2023.3.post1
pyviz_comms==3.0.0
PyYAML==6.0.1
readchar==4.0.5
redis==5.0.1
referencing==0.30.2
regex==2023.10.3
requests==2.31.0
responses==0.18.0
rich==13.6.0
rotary-emb @ file:///path/to/flash-attention/csrc/rotary
rpds-py==0.10.6
s3fs==2023.6.0
safetensors==0.4.0
scikit-learn==1.2.2
scipy==1.11.3
sentencepiece==0.1.99
sentry-sdk==1.32.0
setproctitle==1.3.3
six==1.16.0
smmap==5.0.1
sniffio==1.3.0
soupsieve==2.5
starlette==0.27.0
starsessions==1.3.0
streamlit==1.27.2
sympy==1.12
tenacity==8.2.3
tensorboardX==2.6.2.2
threadpoolctl==3.2.0
tokenizers==0.13.3
toml==0.10.2
toolz==0.12.0
torch @ file:///paht/to/bitorch/packages/torch-2.1.0/torch-2.1.0-cp39-cp39-linux_x86_64.whl#sha256=fb6e26df0f32824d2b2eb1d23f9f074cd9c825969cb1097d6d48a3f2c14cdfe9
torchmetrics==1.2.0
tornado==6.3.3
tqdm==4.66.1
traitlets==5.11.2
transformers==4.31.0
types-python-dateutil==2.8.19.14
typeshed-client==2.4.0
typing_extensions==4.8.0
tzdata==2023.3
tzlocal==5.1
uc-micro-py==1.0.2
urllib3==1.26.18
uvicorn==0.23.2
validators==0.22.0
wandb==0.15.3
watchdog==3.0.0
wcwidth==0.2.8
webencodings==0.5.1
websocket-client==1.6.4
websockets==11.0.3
wrapt==1.15.0
xentropy-cuda-lib @ file:///path/to/flash-attention/csrc/xentropy
xformers @ git+https://github.com/facebookresearch/xformers.git@de59cfc23bc42b42f90b95258a38477ce6a9c38b
xxhash==3.4.1
xyzservices==2023.10.0
yarl==1.9.2
zipp==3.17.0
zstandard==0.21.0
zstd==1.5.5.1
```

</details>