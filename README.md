# Optimization and uncertainty in learning assignment

This project uses sklearn, mlrose--hive, and torch as primary tools. Doing `pip install -r requirements.txt` while in `/ol/` will download any necessary requirements.

Once pip is configured correctly, the baseline neural networks in torch and random optimization studies can be found in `part_1_random_optimization.ipynb`. The baseline construction, part 2 ablations, and part 3 regularizers can be found in `part_2_3_optimizers.ipynb`.

All csv files should be put into a `/data/` directory. All plot outputs can be found within the notebooks themselves, or within the `/plots` directory. Old iterations of both notebooks can be found in `/old`, which will show previous attempts to generate study results before being changed to marginally better result methods mentioned in the notebooks above. 

To run, select the proper python kernel for the Jupyter notebook environment and click "Run All". If there are problems during run time (most likely a result of mistakingly unfound Google Colab set up notation), proceed to the next tab and continue running, all results should still appear without complete completion of each notebook. 