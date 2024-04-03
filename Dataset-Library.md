When using a pre-trained model, make sure to check how it was trained, on which datasets, its limits, and its biases. All of this information should be indicated on its model card.

To fine-tune the model, we follow the below step mainly.

1. Load the dataset from the Hugging Face Hub
2. Preprocess the data with Dataset.map()
3. Load and compute metrics.