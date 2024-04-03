When using a pre-trained model, make sure to check how it was trained, on which datasets, its limits, and its biases. All of this information should be indicated on its model card.

To fine-tune the model, we follow the below step mainly.

1. Load the dataset from the Hugging Face Hub
2. Preprocess the data with Dataset.map()
3. Load and compute metrics.

Datasets provide loading scripts to handle the loading of local and remote datasets. It supports several common data formats, such as:

Data format | Loading script | Example
-- | -- | --
CSV & TSV | csv | load_dataset("csv", data_files="my_file.csv")
Text files | text | load_dataset("text", data_files="my_file.txt")
JSON & JSON Lines | json | load_dataset("json", data_files="my_file.jsonl")
Pickled DataFrames | pandas | load_dataset("pandas", data_files="my_dataframe.pkl")

`
Note: The data_files argument of the load_dataset() function is quite flexible and can be either a single file path, a list of file paths, or a dictionary that maps split names to file paths. You can also glob files that match a specified pattern according to the rules used by the Unix shell (e.g., you can glob all the JSON files in a directory as a single split by setting data_files="*.json")
` 