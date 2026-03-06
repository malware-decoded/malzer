# Malzer

Malzer is a project focused on developing a **toy malware detector** based on machine learning algorithms.  
The models are trained using the [EMBER2024](https://huggingface.co/datasets/joyce8/EMBER2024) dataset, specifically the **Win32** and **Win64** subsets, which correspond to 32-bit and 64-bit Windows PE executable files.

Instead of using the full dataset, Malzer uses **balanced fractions of samples** extracted from these subsets. This approach significantly speeds up the training process and makes the project easier to reproduce, as users do not need to download the entire EMBER dataset. Only the samples included in this repository are required.

## Project Structure

Malzer consists of the following components:

- **notebooks**  
  Exploratory and experimental work, including feature exploration, model comparisons, quick experiments and visualizations.  
  Code in this directory is **not considered production code**.

- **src**  
  Production implementation of Malzer used by the CLI and web application.

  - **features** – feature extraction and normalization from raw samples.
  - **models** – training, loading, saving, and running machine learning models.
  - **pipeline** – orchestration layer responsible for feature extraction, preprocessing, model training and inference workflows.

- **interfaces**  
  Different ways of interacting with Malzer (e.g., CLI tools or a web interface).

- **artifacts**  
  Generated outputs such as trained and serialized models.

- **data**  
  Datasets used during experimentation and model training.