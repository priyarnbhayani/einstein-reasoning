# Einstein’s Three-Way

Compare model responses across three versions of the Zebra puzzle. Changing the clues helps investigate whether apparent success transfers to unfamiliar variants.

## Notebook guide

Open these files in Jupyter. Saved cell outputs and execution metadata have been cleared. Review data paths, model downloads and API calls before running.

- [Einstein_Three_Way_upgraded_metrics](notebooks/Einstein_Three_Way_upgraded_metrics.ipynb)

This source selection excludes the original data, credentials and model weights. Some experiments require additional local inputs.

## Running the notebooks

Prepare a schema and solution for each puzzle variant. Check the original Zebra puzzle, the reworked clues and the Shawshank version separately. The model client reads `OPENAI_API_KEY` from the environment. Calls can incur charges. Keep raw replies and parsed tables separate so an invalid response format can be distinguished from an incorrect solution.

Use a separate environment for this project. Install the main packages with `python -m pip install jupyterlab -r requirements.txt`. Run `python check_example.py` to check `extract_json_object` on small inputs without loading a model or reading the study data. Open the notebooks with `jupyter lab`. Check any installation cells against your hardware before running them.
