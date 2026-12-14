# Team 4: California Housing Analysis

The project uses historical California census block groups to estimate area-level housing values, group similar areas, and compare three assistants that explain the results. It does not estimate current listing or individual home prices.

| Component | Student | Notebook |
|---|---|---|
| Supervised learning: Linear Regression | Zhengjun Yu | [Supervised ML](01-supervised.ipynb) |
| Unsupervised learning: clustering | Sai Sri Charan Yaramati | [Unsupervised ML](02-unsupervised.ipynb) |
| Gen AI 1: Qwen | Givson Gautam | [Qwen](03-qwen.ipynb) |
| Gen AI 2: Gemma 2 | Zachariah Hamilton | [Gemma 2](04-gemma2.ipynb) |
| Gen AI 3: SmolLM2 | Sai Sri Charan Yaramati | [SmolLM2](05-smollm2.ipynb) |

- [Project report](project-report.pdf)
- [Project proposal](project-proposal.pdf)
- [Presentation PDF](presentation.pdf) and [Google Slides](https://docs.google.com/presentation/d/1CeQ8XWzbJqHTzVV2PJhdiqhkW6ia1Wm-CzFUZuaoA7A/edit)
- [Dataset](california_housing.csv) and [data notes](DATA.md)

To rerun: open a notebook in Google Colab. Put the CSV in the Colab session or in a Google Drive folder named `AI 100 Housing`, then run the cells in order. A GPU is recommended for the model notebooks. For Gemma, obtain model access and use your own Hugging Face token in Colab Secrets; do not add it to the repository.
