
# City Air Quality Report Generator

An AI-powered web application that analyzes city air quality data and generates easy-to-understand reports using Python, Pandas, Streamlit, and Groq AI.

## Project Overview

The City Air Quality Report Generator helps users understand air quality levels across different cities.

Users can upload a CSV dataset, view AQI statistics, compare cities, and generate AI-powered weekly reports.

**Note:** The sample dataset used in this project is synthetic and is intended for demonstration and educational purposes only. It does not represent actual pollution measurements.

## Technologies Used

- Python
- Streamlit
- Pandas
- Groq API
- Plotly
- python-dotenv

## Features

- Upload and validate CSV files.
- Display uploaded dataset.
- Classify AQI into official Indian AQI categories.
- Display AQI category summaries.
- Calculate city-wise average AQI.
- Calculate weekly average AQI.
- Identify best and worst AQI days.
- Display AQI trend charts.
- Generate AI-powered weekly air quality reports.
- Generate AI-powered city comparisons.
- Download generated reports.

## Project Structure

```text
City-Air-Quality-Report-Generator/
│
├── app.py
├── generate_data.py
├── requirements.txt
├── README.md
├── .env.example
├── .gitignore
├── test-log.md
│
├── data/
│   └── air_quality.csv
│
└── prompts/
    ├── weekly_report.txt
    └── city_comparison.txt
```

## How to Run the Project

1. Clone the repository.
2. Open the project folder.
3. Create a virtual environment:

   `py -m venv .venv`

4. Activate the environment:

   `.\.venv\Scripts\Activate.ps1`

5. Install dependencies:

   `pip install -r requirements.txt`

6. Create a `.env` file and add your Groq API key:

   `GROQ_API_KEY=your_groq_api_key_here`

7. Run the application:

   `streamlit run app.py`

## AI Workflow

- Pandas calculates AQI statistics and categories.
- Groq AI generates explanations and public-friendly reports.
- Prompt templates are stored in the prompts folder.
- AI-generated category information is checked against Pandas-calculated categories.
- AI does not calculate or modify the original statistics.

## AI Model

Groq API with the `openai/gpt-oss-20b` model.

## Testing

The application was tested with 10 different inputs.

Test cases include:
- AI weekly report generation.
- AI city comparison.
- Missing CSV columns.
- Empty CSV file.
- AQI values above 500.
- Non-numeric AQI values.
- Empty city names.
- Missing dates.
- Invalid date formats.
- Missing numeric values.

See `test-log.md` for detailed results and prompt improvement testing.

## Prompt Improvement

The weekly report prompt was improved to make health precautions short, clear, and understandable to the general public.

The improved prompt was tested successfully.

## Responsible AI

- Pandas is responsible for statistical calculations.
- AI is used only for explanations and report generation.
- AI-generated AQI categories are checked against calculated categories.
- No medical diagnosis or treatment advice is provided.
- Synthetic data is clearly identified as synthetic.
- API keys are stored in environment variables and should never be committed to GitHub.

## Future Improvements

- Use real-time air quality datasets.
- Add more cities.
- Improve report visualization.
- Deploy the application online.

## Author

Developed as an academic project.

## Live Demo

Try the deployed application here:

https://city-air-quality-report-generator-bnexyfyv5aardq8mrhjwye.streamlit.app/
