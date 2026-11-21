# 7. Installation & Configuration

## 7.1 System Prerequisites
* Python 3.9+ installed and added to system PATH.

## 7.2 Step-by-Step Installation
1. Install required Python packages:
   \\\ash
   pip install -r requirements.txt
   \\\
2. Create your local environment configuration by copying .env.example to .env:
   \\\ash
   copy .env.example .env
   \\\
3. Configure your Atlassian credentials and regional JQL strings inside .env.

## 7.3 Running the Application
Execute the application via Python or the provided Windows batch script:
\\\ash
python app.py
\\\
Access the dashboard in your web browser at **\http://127.0.0.1:8000\**.
