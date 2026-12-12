\# Job Market \& Skills Intelligence



\## 1. Project Overview



The Job Market \& Skills Intelligence project analyzes job postings to understand job market trends, salary patterns, employment types, and technical skills mentioned in job descriptions.



\## 2. Problem Statement



The objective is to explore job postings across different countries, identify common job roles and technical skills, compare AI-related and non-AI-related jobs, and understand salary patterns.



\## 3. Dataset Source



Dataset file: `D:\OMKAR KOKATE\Data Science\Job-Market-Skills-Intelligence\data\raw\ai_job_market_dataset.csv`



The project uses job posting information such as job title, company, location, country, employment type, salary, job description, and AI-related classification.



\## 4. Libraries Used



\- Python

\- NumPy

\- Pandas

\- Matplotlib

\- Seaborn

\- Jupyter Notebook



\## 5. Project Workflow



1\. Load the original dataset.

2\. Explore columns, data types, and dataset structure.

3\. Check missing values and duplicate records.

4\. Clean the data and prepare salary columns.

5\. Analyze job roles, companies, locations, and countries.

6\. Analyze employment types and salary statistics.

7\. Identify technical skills using keyword matching.

8\. Compare AI-related and non-AI-related jobs.

9\. Create Matplotlib and Seaborn visualizations.

10\. Document findings, limitations, and conclusions.



\## 6. Key Analysis



\- Job role and company analysis

\- Country and location analysis

\- Employment type analysis

\- Salary statistics and comparisons

\- Technical skill frequency analysis

\- AI vs Non-AI job analysis

\- Additional country-wise analysis



\## 7. Visualizations



\### Matplotlib

\- Top 10 Job Roles

\- Job Postings by Country

\- Top 10 Technical Skills

\- Salary Distribution



\### Seaborn

\- Salary Distribution

\- AI vs Non-AI Salary Comparison

\- Technical Skills Comparison

\- Salary Correlation Heatmap



\## 8. Key Findings



\- Data Scientist–Artificial Intelligence was the most frequently occurring AI-related job title in India in the analyzed dataset.

\- Job posting counts differed across the countries included in the dataset.

\- Git, Excel, and Machine Learning were among the frequently mentioned skills in the keyword-based analysis.

\- Employment type information was missing in many records.

\- Salary analysis requires caution because the dataset contains different currencies and some unusually high values.



\## 9. Dataset Limitations



\- Some salary values were missing and filled using median values.

\- Salaries use different currencies and are not directly comparable without conversion.

\- Many records have missing employment type information.

\- Keyword-based skill analysis may miss skills expressed in different forms or contexts.

\- Outliers can affect salary statistics and visualizations.

\- The dataset may not represent the entire job market.



\## 10. Conclusion



This project provided practical experience in data cleaning, exploratory data analysis, salary analysis, technical skill analysis, and data visualization using Python. It demonstrated how Python libraries can help extract insights from job posting data while highlighting the importance of understanding dataset limitations.



\## 11. Instructions to Run the Notebook



1\. Install Python and Jupyter Notebook or use an IDE that supports notebooks.

2\. Install the required libraries:



&#x20;  `pip install numpy pandas matplotlib seaborn jupyter`



3\. Place the original dataset in the `data/raw/` folder.

4\. Open `D:\OMKAR KOKATE\Data Science\Job-Market-Skills-Intelligence\notebook\Job_Market_Skills_Intelligence.ipynb`.

5\. Run the notebook cells in order, from top to bottom.

6\. Check that the required dataset paths and output folders exist before running the analysis.

