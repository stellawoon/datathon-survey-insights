# SDS Datathon’26
## Team Overfitted
## Category B


### Instructions for setting up the environment to run main.ipynb 
- commands in the bracket should be run in the command line in the folder with main.ipynb

1. Create a virtual environment (py -m venv venv)
2. Pip install the required packages (pip install -r "requirements.txt")
3. Activate the virtual environment (cd venv/scripts/avtivate)
4. In order to run the AI generated report, you need a Gemini API Key. You can get one for free at https://aistudio.google.com/api-keys
5. Create a file named ".env" in the same folder as main.ipynb
6. In the .env file, write 
    GEMINI_API_KEY=insert_your_api_key_from_part_4_here
7. Select the venv as the kernel in main.ipynb
8. Click "Run All"
9. The code will take a while to run, and the interactive dashboard will apppear at the bottom of the main.ipynb file
10. If any code block fails, trace the code and re-run that code block. Sometimes Gemini models might me temporarily overloaded when there are multiple consectutives API calls. This script uses the model 'gemma-3-12b-it'. Different models may give different output and unexpected results/errors. 

### Key Insights and Findings
#### 1. Improving Redundancy and Design of Survey Questions
- Several demographic variables exhibited little to no variability within the sampled population
   - Language, highest_qualification, and nationality
   - Future iterations of the survey may consider omitting these questions
- Strong association was observed between Country and City
    - Future surveys could consider collecting only one level of location granularity
- Multi-select information-seeking questions (info_roles, info_career, info_comp, info_culture, info_process) exhibited notable negative correlations
    - Suggests that response options are meaningfully differentiated
    - Minor refinements to phrasing or the addition of brief clarifying examples may further reduce overlap and improve interpretability

#### 2. Improving Survey Response Rates
- Sharp drop-off of partial responses suggests that survey engagement strategies could be implemented to encourage participants to finish
    - One approach could be to break the survey into smaller sections or implement progress bars to show respondents how much is left
- Improving the survey experience for Android users, perhaps optimizing the mobile interface or addressing performance issues, could increase survey completion rates
- Targeting Natural Science, Geography, and Mathematical Science majors with more personalized or tailored survey content could help maintain their engagement
- Year 4 students demonstrate higher engagement and can be targeted with more relevant or final-year-focused survey content to boost their response rates

#### 3. Specific Areas for Improving Employer Attractiveness
- Main group that perceives the employer poorly are Yale-NUS students, in particular those from Business/Management
    - More can be done to reach out to these students to discover why such a negative perception exists
- Main critical gaps come from the categories of Career (Career progression and development), Roles (Types of roles available) and Culture (Work-life balance and culture)
    - Roles is the main category that should be focused on
- Company seems to be doing alright for the categories of Process (Application and interview process) and Comp (Compensation and benefits)

