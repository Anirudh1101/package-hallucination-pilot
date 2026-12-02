# Package Hallucination Pilot Study

Pilot study for our Research Methodology paper on package hallucination ("slopsquatting") in LLM-generated code: how often an AI coding assistant suggests software packages that do not exist.

**Authors:** Vansh Rana, Anirudh Singh Aswal, Hardik Trivedi, Yash Shrivastava

## Files
| File | Contents |
|---|---|
| `package_hallucination_pilot.ipynb` | Google Colab notebook that runs the full experiment, with its outputs |
| `results.zip` | Sampled prompts with Hindi translations, all 480 Gemini responses, and the PyPI/npm check results |
| `IEEE_Research_Paper.pdf` | The paper (IEEE format) |

## Method
- **Prompts:** 60 coding prompts (30 Python, 30 JavaScript) sampled from the public dataset of Spracklen et al. (2025): https://zenodo.org/records/14676377
- **Model:** `gemini-flash-lite-latest` via the Gemini API, temperature 0.7
- **Conditions:** English vs Hindi prompts × baseline vs guardrail system prompt × 2 samples = 480 responses
- **Check:** every imported or installed package checked against PyPI and npm, flagged names reviewed manually

## Key results
- 1.81% of package references were hallucinated (7 of 386), from 2 of 60 prompts
- The guardrail system prompt did not reduce hallucination (2.08% vs 1.55%)
- Hindi prompts produced fewer hallucinations than English (0.52% vs 3.09%, not significant)
- Hallucinated names: `webpack-node-polyfill` (real: `node-polyfill-webpack-plugin`) and `itk-widgets` (real: `itkwidgets`)

## How to run
Open the notebook in Google Colab, choose **Runtime → Run all**, and paste a free Gemini API key when asked.
