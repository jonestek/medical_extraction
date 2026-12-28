# Medical Transcription Extractor, ICD Linker & Visualizer

A Python data pipeline that uses OpenAI (`gpt-4o-mini`) and Pydantic schemas to parse unstructured clinical notes into validated records—linking patient ailments to ICD codes—and generates visual insights using Matplotlib and Seaborn. This would be beneficial to healthcare and insurance organizations.

## Key Features
* **ICD Code Mapping:** Identifies patient ailments from free-text clinical notes and links them to corresponding ICD codes.
* **Schema-Enforced Extraction:** Uses Pydantic to guarantee consistent, structured fields (ailments, ICD codes, patient age, recommended care, and medical specialty).
* **Clinical Data Visualization:** Uses Matplotlib and Seaborn to plot trends across extracted ailments and the number of transcriptions.

## Files in This Repository
* `main_py.py`: Runs the extraction, ICD-linking, and visualization workflow.
* `requirements.txt`: Lists the Python dependencies (`openai`, `pydantic`, `pandas`, `matplotlib`, `seaborn`) required to run the script.

## Prerequisites
* Python 3.9 or higher
* An active OpenAI API key

## Sample Visualizations

![Clinical Data Visualization](patient_injury_and_treatment_by_age_chart.png)


## Local Setup and Usage

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd medical_extraction
   ```

2. **Create and activate a virtual environment:**
   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set your API key and run the script:**
   ```powershell
   \$env:OPENAI_API_KEY="your_api_key_here"
   python main_py.py
   ```
