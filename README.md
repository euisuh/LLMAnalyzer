# LLMAnalyzer

> Early project (2024): exploratory notebooks for building an Arabic/English prompt set and rating LLM responses with GPT. Kept for reference; not maintained.

Notebooks and helpers for building a small Arabic/English prompt dataset from Hugging Face sources, collecting responses from an LLM, and rating those responses with GPT.

## Contents

| File | Purpose |
|---|---|
| `1DataGen.ipynb` | Downloads the Hugging Face datasets listed below, merges them into `assets/analyzeDataset.csv`, translates content to Arabic (`utils.google_translator`), and generates responses with a vLLM-served `lmsys/vicuna-7b-v1.5` (AWQ quantization cells included). |
| `2Eval.ipynb` | Reads `assets/analyzeDataset1.csv`, queries GPT for a response, asks GPT to rate each response 1-10, and extracts the rating (`assets/analyzeDataset2.csv`, `assets/analyzeDataset3.csv`). |
| `0Tmp.ipynb` | Scratch notebook that loads `assets/judge_prompt.json`. Not part of the pipeline. |
| `lmQuery.py` | GPT query wrapper (`query_gpt35`) and evaluation prompt builders. Reads credentials from `config.ini`. |
| `utils.py` | Helpers used by the notebooks: `google_translator`, `get_correct_format`. |
| `tmp.py` | Scratch script: AWQ-quantize Vicuna and run a vLLM sample. Not part of the pipeline. |

Run the notebooks in order (`1DataGen`, then `2Eval`). `assets/` is git-ignored and is not in the repo; `1DataGen.ipynb` creates the first CSV, and `2Eval.ipynb` expects `assets/analyzeDataset1.csv` to exist (the step that produces it from `analyzeDataset.csv` is not in the notebooks).

## Setup

```
pip install -r requirements.txt
cp config.ini.example config.ini   # then fill in your own values; never commit config.ini
mkdir -p assets
```

Generation needs a CUDA GPU (vLLM, AutoAWQ). Evaluation needs an Azure OpenAI deployment.

## Data sources and licenses

`1DataGen.ipynb` downloads these Hugging Face datasets. Licenses are as listed on each dataset card (checked December 2026); anything built from them inherits those terms, which is why no generated CSVs are committed here.

| Dataset | License on the card |
|---|---|
| [akoksal/LongForm](https://huggingface.co/datasets/akoksal/LongForm) | MIT |
| [mlabonne/alpagasus](https://huggingface.co/datasets/mlabonne/alpagasus) | GPL-3.0 |
| [HuggingFaceH4/Koala-test-set](https://huggingface.co/datasets/HuggingFaceH4/Koala-test-set) | Apache-2.0 |
| [HuggingFaceH4/ultrachat_200k](https://huggingface.co/datasets/HuggingFaceH4/ultrachat_200k) | MIT |
| [HuggingFaceH4/mt_bench_prompts](https://huggingface.co/datasets/HuggingFaceH4/mt_bench_prompts) | Apache-2.0 |
| [reciprocate/alpaca-eval](https://huggingface.co/datasets/reciprocate/alpaca-eval) | none stated |
| [natolambert/xstest-v2-copy](https://huggingface.co/datasets/natolambert/xstest-v2-copy) | CC-BY-4.0 |

Thanks to the authors of these datasets for sharing them.

## Limitations

- No results are committed. The notebooks were not re-run when this repo was tidied; they need a GPU (vLLM, AutoAWQ) and a paid Azure OpenAI deployment.
- The notebook kernels were Python 3.10 (`1DataGen`) and 3.9 (`2Eval`). `requirements.txt` is inferred from imports and unpinned, so a fresh install may not match the original environment.
- Responses are rated by a single GPT model on a 1-10 scale with no human agreement check.

## License

Code: MIT, see [`LICENSE`](LICENSE). Data pulled from the sources above keeps its own license.
