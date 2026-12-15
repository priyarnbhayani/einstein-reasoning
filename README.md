# Einstein’s Three-Way

I changed the clues in the Zebra puzzle but kept the same categories. That gave the puzzle a different solution. The [notebook](notebooks/Einstein_Three_Way_upgraded_metrics.ipynb) reports 100% of entries correct on the original and 96% on the revised version. I counted the revised table as an incomplete solution.

I also tried a third version set in Shawshank to see what happened when the setting changed.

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
