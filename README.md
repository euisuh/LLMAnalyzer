# LLMAnalyzer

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

### Datasets from Hugging Face

I have utilized the following datasets from Hugging Face:

- [Akoksal/LongForm](https://huggingface.co/datasets/Akoksal/LongForm)
- [Mlabonne/alpagasus](https://huggingface.co/datasets/Mlabonne/alpagasus)
- [HuggingFaceH4/Koala-test-set](https://huggingface.co/datasets/HuggingFaceH4/Koala-test-set)
- [HuggingFaceH4/ultrachat_200k](https://huggingface.co/datasets/HuggingFaceH4/ultrachat_200k)
- [HuggingFaceH4/mt_bench_prompts](https://huggingface.co/datasets/HuggingFaceH4/mt_bench_prompts)
- [reciprocate/alpaca-eval](https://huggingface.co/datasets/reciprocate/alpaca-eval)
- [natolambert/xstest-v2-copy](https://huggingface.co/datasets/natolambert/xstest-v2-copy)

These datasets are available for further exploration and analysis.

I extend my sincere thanks to the authors for generously sharing these datasets.

The dataset is available at [this link](https://huggingface.co/datasets/euisuh15/fanar-analyzer).