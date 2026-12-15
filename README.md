# Einstein’s Three-Way

I tested a language model on three versions of the Zebra puzzle. For the second version, I kept the categories and changed the clues so the puzzle had a different solution. The third version used a new setting, Shawshank.

The model filled in every entry correctly on the original puzzle and 96% on the revised one. The [notebook](notebooks/Einstein_Three_Way_upgraded_metrics.ipynb) records both the percentage of correct entries and whether the model solved the whole puzzle.

Each version needs its own answer table. The original model replies and API key are omitted.

## Running the notebook

Prepare a schema and solution for each puzzle variant. Check the original Zebra puzzle, the reworked clues and the Shawshank version separately. The model client reads `OPENAI_API_KEY` from the environment. Calls can incur charges. Keep raw replies and parsed tables separate so an invalid response format can be distinguished from an incorrect solution.

Try `extract_json_object` on a sample reply before making a paid request. The check runs locally.

```sh
# In a separate Python environment
python -m pip install jupyterlab -r requirements.txt
python check_example.py
jupyter lab
```

Review the setup cells before making API calls. The written comparison remains in the notebook, with outputs and execution counts cleared.
