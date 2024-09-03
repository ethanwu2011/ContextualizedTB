# ContextualizedTB

This project focuses on employing a contextualized machine learning framework to model and predict tuberculosis (TB) treatment outcomes by incorporating diverse patient-specific factors, including co-morbidities, demographic information, and clinical variables. The approach is designed to improve the accuracy and personalization of TB treatment strategies, particularly for patients with complex co-morbidities like HIV, diabetes, and anemia.

Table of Contents
Introduction
Project Structure
Data
Methodology
Results
Requirements
Setup and Installation
Usage
References
Acknowledgments
Introduction
Tuberculosis remains a significant global health issue, particularly when compounded by co-morbidities that complicate treatment and affect patient outcomes. This project leverages a contextualized learning framework, which includes a context encoder that models patient-specific contexts, to improve treatment efficacy predictions. The model is trained on the TB Portals dataset, incorporating data from over 3,000 patients, to capture the heterogeneous effects of these contexts on treatment success.

Project Structure
The project is organized as follows:

bash
Copy code
tb-project/
├── data/                     # Directory for raw and processed data
├── src/                      # Source code for model, preprocessing, and analysis
│   ├── __init__.py
│   ├── preprocessing.py      # Preprocessing scripts
│   ├── analysis.py           # Analysis scripts
│   ├── models.py             # Model definition and training scripts
├── notebooks/                # Jupyter notebooks for exploratory analysis
├── tests/                    # Unit tests for code validation
├── figures/                  # Directory for storing generated figures and plots
├── README.md                 # Project documentation
├── requirements.txt          # Python dependencies
└── .gitignore                # Files to ignore in version control
Data
The project uses the TB Portals dataset, which includes multimodal data from over 14,422 TB patients. The final analysis focuses on 3,313 patients with complete data on survival outcomes, X-ray imaging, clinical co-morbidities, and demographic information.

Dataset Summary:
Training Set: Contains data from multiple regions, demographic groups, and co-morbidity categories.
Testing Set: Similar structure as the training set, used for model evaluation.
Methodology
Contextualized Modeling:
The core of this project is the contextualized machine learning model, which includes:

Context Encoder: A multi-layer perceptron (MLP) that processes patient-specific data to generate context-specific model parameters.
Logistic Regression: Used for predicting survival/mortality outcomes based on treatments and patient contexts.
Benchmarking: The model’s performance is compared across different configurations—using only treatments, treatments with contextual data, and a fully contextualized model.
Key Components:
Homogeneous Effects: Analysis of direct effects of patient contexts (e.g., anemia, HIV status) on TB outcomes.
Heterogeneous Effects: Identification of context-treatment interactions, revealing the most impactful factors on treatment efficacy.
Results
The contextualized model outperforms traditional statistical models and black-box machine learning models, achieving a predictive accuracy of 92.3%. The model successfully disentangles the effects of patient-specific contexts, providing actionable insights for personalized TB treatment.

Figures and Tables:
Model Accuracy: A detailed comparison of accuracy across different models and datasets.
Contextual Effects: Visualizations showing the impact of patient contexts on treatment outcomes.
Requirements
Python 3.7 or higher
Required Python packages listed in requirements.txt
Setup and Installation
Clone the repository:

bash
Copy code
git clone https://github.com/username/tb-project.git
cd tb-project
Create a virtual environment:

bash
Copy code
python -m venv env
source env/bin/activate  # On Windows: .\env\Scripts\activate
Install dependencies:

bash
Copy code
pip install -r requirements.txt
Usage
Data Preprocessing: Run the preprocessing script to clean and prepare the data:

bash
Copy code
python src/preprocessing.py
Model Training: Train the contextualized model using:

bash
Copy code
python src/models.py
Analysis: Use the analysis scripts or Jupyter notebooks in the notebooks/ directory to explore the model results and generate figures.

References
Please refer to the bibliography in the provided LaTeX document for the complete list of references.

Acknowledgments
This work utilizes data from the TB Portals project, and we acknowledge the contributions of the research team involved in this study.
