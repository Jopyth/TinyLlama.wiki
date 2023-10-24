This is meant to complement the [official guide](https://github.com/jzhang38/TinyLlama/blob/main/PRETRAIN.md#data-preparation) on dataset preparation.

### Data Preparation

#### Download Datasets
Download the Slimpajama and Starcoderdata datasets to your chosen directory.
```bash
cd /path/to/dataset
git lfs install
git clone https://huggingface.co/datasets/cerebras/SlimPajama-627B
git clone https://huggingface.co/datasets/bigcode/starcoderdata
```
The SlimPajama dataset eats 893GB diskspace and the starcoderdata takes 290GB.

#### Tokenize data
Use the provided scripts to tokenize the datasets and divide them into chunks. The path `data/llama` should lead to a directory containing the llama tokenizer (i.e. [tokenizer.model](https://huggingface.co/decapoda-research/llama-7b-hf/blob/main/tokenizer.model)). If you used the original setup guide, you may be missing the `zstandard` package, you could install it with pip.
```bash
# skip starcoderdata for now, we can train without it at first
# python scripts/prepare_starcoder.py --source_path /path/to/starcoderdata/ --tokenizer_path data/llama --destination_path data/slim_star_combined --split train --percentage 1.0
python scripts/prepare_slimpajama.py --source_path /path/to/SlimPajama --tokenizer_path data/llama  --destination_path data/slim_star_combined --split validation --percentage 1.0
python scripts/prepare_slimpajama.py --source_path /path/to/SlimPajama --tokenizer_path data/llama  --destination_path data/slim_star_combined --split train --percentage 1.0
```
The processed data will take 1.8T storage.