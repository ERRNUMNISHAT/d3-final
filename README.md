Noise-Robust Fault Diagnosis in Rotating Machinery Using Kolmogorov–Arnold Networks
CS877 – Deliverable 3
1. Project Overview
This repository contains the code, experiments, results and supporting materials prepared for my CS877 Deliverable 3 research project, titled Noise-Robust Fault Diagnosis in Rotating Machinery Using Kolmogorov–Arnold Networks.
The main purpose of this work is to reproduce and evaluate a KAN-based approach for fault diagnosis in rotating machinery. I also compare its performance with two commonly used neural-network models: a Multilayer Perceptron (MLP) and a one-dimensional Convolutional Neural Network (1D-CNN).
The experiments mainly use the Case Western Reserve University (CWRU) bearing dataset. The repository also retains the MaFaulDa dataset and the supporting materials from the reproduced research workflow.

2. Repository Structure
The main files and folders are organized as follows:
File or folder	Purpose
data/	Dataset files used in the experiments
pykan/	KAN implementation and related files
utils.py	Utility functions used by the reproduction code
CWRU.ipynb	Notebook for the CWRU experiments
MaFaulDa.ipynb	Notebook for the MaFaulDa experiments
results/	Experimental results, archives and supporting figures
manuscript/	Manuscript materials and the one-page manuscript plan
main.tex	Main LaTeX manuscript file, if present in the repository root
results_discussion.tex	LaTeX source for the Results and Discussion section
references.bib	References used in the manuscript
requirements.txt	Python package requirements


3. Experiments Included
The project covers several parts of the fault-diagnosis evaluation.
First, I reproduced the KAN-based classification workflow and examined the feature-selection and model-selection stages. I then evaluated the CWRU classification results using three random seeds to check whether the performance remained consistent across different runs.
For comparison, I implemented MLP and 1D-CNN baseline models using the selected input features. I also examined computational requirements, including training time, inference latency, model parameters and memory usage.
An additional part of the work investigates how classification performance changes under different signal-to-noise ratio (SNR) conditions. This helps assess the behaviour of the models when vibration signals are affected by noise.


4. Main Experimental Results
The three-seed CWRU evaluation produced the following mean weighted F1-scores:
Model	Mean weighted F1-score
KAN	99.63%
MLP	97.78%
1D-CNN	98.15%
The results show that KAN achieved the highest mean weighted F1-score among the three evaluated models.
However, classification performance is not the only consideration. The computational-cost experiments also examine the time and resources required by each model. This provides a more complete view of the trade-off between classification performance and computational efficiency.
These values represent the evaluated three-seed CWRU experiments and should not be interpreted as results for every dataset or noise condition.


5. Software and Environment
The experiments were carried out using Python and PyTorch. The original experimental environment included the following main components:
•	Python 3.13
•	PyTorch 2.11
•	CUDA-enabled GPU execution
•	pykan 0.2.8
•	NumPy
•	pandas
•	scikit-learn
•	Matplotlib
To install the dependencies listed in the repository, run:
pip install -r requirements.txt
Some experiments were performed using GPU acceleration. Running them on a CPU may also be possible, but training and evaluation can take longer.
The exact environment and dataset paths may need to be adjusted when running the notebooks on a different machine.


6. Running the Experiments
The main reproduction notebooks are:
CWRU.ipynb
MaFaulDa.ipynb
They can be opened using Jupyter Notebook or Kaggle.
Before running them, make sure the required datasets are available and that the file paths inside the notebooks point to the correct locations.
The notebooks contain the original reproduction workflow. The additional experiments and archived results are provided separately in the relevant result folders.
For consistency, the random seeds and experimental settings used in the reported evaluation should be retained when repeating the experiments.


7. Tables, Figures and Result Regeneration
The Results and Discussion section includes tables and figures generated from the experimental outputs.
The main source materials required for these outputs are summarized below:
Report output	Required experimental material
Three-seed model comparison	KAN and baseline results across the three seeds
Computational-cost comparison	Training, inference and resource-usage measurements
F1-score versus SNR	Noise-robustness experiment results
Feature-selection Pareto figure	Feature-selection experiment outputs
Confusion matrices	Seed-level predictions and confusion-matrix results
The original notebooks provide the experimental workflows used to obtain the results. The uploaded archives preserve outputs from the completed runs.
Regeneration commands: Dedicated commands for automatically regenerating each report table and figure will be documented here once the corresponding generation scripts have been included and tested.
At present, the presence of a result archive does not by itself guarantee that every figure or table can be regenerated automatically from a single command. This distinction is important for anyone attempting to reproduce the reported results.


8. Raw Experimental Results
The repository includes archived outputs from the main experimental runs, including:
•	SEED_123_FINAL_RESULTS.zip
•	SEED_2026_FINAL_RESULTS.zip
•	MLP_CNN_Baselines_3Seeds.zip
Additional CSV files, figures and supporting experiment outputs are available in the relevant result folders.
These files are retained to make it possible to inspect the completed experiments and compare the results with those reported in the manuscript.
The archives should be extracted when individual result files are needed for further analysis. Where automatic regeneration is required, the corresponding generation scripts and their input files must also be available.


9. Manuscript Materials
The manuscript/ folder contains the supporting materials for the research manuscript.
These materials include the available LaTeX source files, bibliography, manuscript figures, source archive and the one-page manuscript plan.
The manuscript is prepared using the IEEE journal article format, with IEEEtran as the document class.


10. Reproducibility and Limitations
An important part of this project is keeping the experimental settings and outputs available for inspection.
The repository therefore retains the original reproduction notebooks, supporting implementation files, dataset materials and completed experiment archives.
However, reproducing the complete experiments requires the correct datasets, Python dependencies, computational environment and experimental settings. Some GPU-based experiments may also require a compatible CUDA device.
The archived results allow the reported outputs to be inspected, but a fully automated reproduction of every table and figure still depends on adding and verifying the corresponding output-generation scripts.


11. Target Journal
Target journal: IEEE Transactions on Instrumentation and Measurement.
The journal was selected because the project focuses on vibration-signal analysis, condition monitoring and automated fault diagnosis in rotating machinery. These topics are closely related to measurement information processing and diagnostic applications.
The journal is indexed in the Science Citation Index Expanded (SCIE) and Scopus.


12. Academic Use and Acknowledgement
This repository was prepared as part of the CS877 Deliverable 3 research reproduction and evaluation work.
The original research methodology, implementation and datasets should be appropriately acknowledged when this repository is used for further research or development.
The additional experiments and comparisons are documented as part of this project, and the reported results should be interpreted within the scope of the datasets and experimental settings used.
Project: CS877 – Deliverable 3
Working title: Noise-Robust Fault Diagnosis in Rotating Machinery Using Kolmogorov–Arnold Networks

