# SENTIMENT_ANALYSIS_MODEL_FOR_QUESTIONNAIRE_RESPONSES

This project is part of my thesis for the fourth-year Computer Science program at Chiang Mai Rajabhat University. The objective is to compare and present methods of applying Machine Learning within the Computer Science department.
The web application developed herein serves solely as a demonstration to showcase the results and is not intended for production deployment.

## Project Structure

- **SENTIMENT_ANALYSIS_MODEL_FOR_QUESTIONNAIRE_RESPONSES/Dataset**:

      Contains datasets used for training and testing the model.
  
- **SENTIMENT_ANALYSIS_MODEL_FOR_QUESTIONNAIRE_RESPONSES/DataPreprocessing/**:

      Includes Jupyter Notebooks utilized for Data Preprocessing processes.
      (i.e., Tokenization and Features Extraction).
  
- **SENTIMENT_ANALYSIS_MODEL_FOR_QUESTIONNAIRE_RESPONSES/ModelDevelopment/**:
  
      Includes Jupyter Notebooks utilized for model development and testing.
      (i.e., Create Model pipeline, and Training and Testing process).
  
- **SENTIMENT_ANALYSIS_MODEL_FOR_QUESTIONNAIRE_RESPONSES/DataPreprocessing/**:

      Includes Jupyter Notebooks utilized for model development and testing.
      (i.e., Naive Bayes in form of .pickle file)
  
- **SENTIMENT_ANALYSIS_MODEL_FOR_QUESTIONNAIRE_RESPONSES/senti_web/**:

      Houses the web application code for demonstration purposes.
  
- **requirements.txt**: Lists the necessary Python packages.

## Installation and Usage

1. **Clone this repository to your local machine:**

   ```bash
   git clone https://github.com/1am8anana/SENTIMENT_ANALYSIS_MODEL_FOR_QUESTIONNAIRE_RESPONSES.git
   cd SENTIMENT_ANALYSIS_MODEL_FOR_QUESTIONNAIRE_RESPONSES
   ```
2. **Create and activate a virtual environment and Install the required packages::**
   
   ```bash
   python3 -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   
   # or
   pip install pythainlp scikit-learn xgboost flask notebook
   ```

3. **Run the web application for demonstration (on local computer):**
   
   ```bash
   cd senti_web
   python app.py
   ```

#### Contact ####

If you have any questions or suggestions, please reach out at GitHub: 1am8anana or E-Mail: 1am8anana@gmail.com
