# ContextualizedTB

This project focuses on employing a contextualized machine learning framework to model and predict tuberculosis (TB) treatment outcomes by incorporating diverse patient-specific factors, including co-morbidities, demographic information, and clinical variables. The approach is designed to improve the accuracy and personalization of TB treatment strategies, particularly for patients with complex co-morbidities like HIV, diabetes, and anemia.

## Abstract
Tuberculosis (TB) is a major global health challenge, and is compounded by co-morbidities such as HIV, diabetes, and anemia, which complicate treatment outcomes and contribute to heterogeneous patient responses. Traditional models of TB often overlook this heterogeneity by focusing on broad, pre-defined patient groups, thereby missing the nuanced effects of individual patient contexts. We propose moving beyond coarse subgroup analyses by using contextualized modeling, a multi-task learning approach that encodes patient context into personalized models of treatment effects, revealing patient-specific treatment benefits. Applied to the TB Portals dataset with multi-modal measurements for over 3,000 TB patients, our model reveals structured interactions between co-morbidities, treatments, and patient outcomes, identifying anemia, age of onset, and HIV as influential for treatment efficacy. By enhancing predictive accuracy in heterogeneous populations and providing patient-specific insights, contextualized models promise to enable new approaches to personalized treatment and precision medicine.

## Data
**Note**: The code is designed to work with the `patient_data.csv` file from the TB Portals dataset. The Tb Portals dataset must be obtained through the TB Portals site. Given restrictions on the DUA, the data cannot be made publically available through this Repository. Please Visit the TB Portals Site to get access. 

## Methodology
### Contextualized Modeling
The core of this project is the contextualized machine learning model, which includes:

- **Context Encoder**: A Contextualized Neural Network that processes patient-specific data to generate context-specific model parameters.
- **Logistic Regression**: Used for predicting survival/mortality outcomes based on treatments and patient contexts.
- **Benchmarking**: The model’s performance is compared across different configurations—using only treatments, treatments with contextual data, and a fully contextualized model.

## Requirements
- Python 3 or higher
- Required Python packages listed in `requirements.txt`

## Ethical Considerations
- **Data Use Agreement (DUA)**: The data used in this project is subject to a DUA. Researchers must obtain the necessary permissions to access and use the TB Portals data.
- **Privacy and Confidentiality**: All patient data must be handled in compliance with applicable privacy laws and regulations.
- **Responsible Use**: The findings and tools provided by this project should be used to enhance patient care and advance scientific understanding, adhering to ethical guidelines.

## Citation
If you use this code or work in your research, please cite:

```bibtex
@article{wu2024patient,
  title={Patient-Specific Models of Treatment Effects Explain Heterogeneity in Tuberculosis},
  author={Wu, Ethan and Ellington, Caleb and Lengerich, Ben and Xing, Eric P.},
  journal={ML4H 2024 - Findings Track Collection Machine Learning for Health (ML4H)},
  year={2024}
}

## Contact
- Ethan Wu: etw46@pitt.edu
