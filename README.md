# Job Hunter

Job Hunter is a web application designed to help job seekers analyze their resumes, get job recommendations based on their skills, and improve their resumes with actionable insights. It also provides a resume builder to create professional resumes effortlessly.

---

## Features

1. **Resume Analysis**:
   - Upload your resume in PDF format.
   - Get a detailed analysis of your resume, including:
     - **Pros and Cons**: Identify strengths and weaknesses in your resume.
     - **Skill Gaps**: Discover skills you need to master for your desired job roles.
     - **Keyword Extraction**: Extract relevant keywords from your resume.

2. **Job Recommendations**:
   - Based on the skills and keywords extracted from your resume, Job Hunter recommends relevant job listings from top job portals.

3. **Resume Builder**:
   - Create professional resumes with ease using our intuitive resume builder.
   - Choose from multiple templates and customize your resume.

4. **Skill Suggestions**:
   - Get personalized suggestions for skills to learn based on your career goals and current resume.

5. **User-Friendly Interface**:
   - Clean and responsive design that works seamlessly on both desktop and mobile devices.

---

## Technologies Used

- **Frontend**:
  - HTML, CSS, JavaScript
  - [Tailwind CSS](https://tailwindcss.com/) for styling
  - [Font Awesome](https://fontawesome.com/) for icons

- **Backend**:
  - [Flask](https://flask.palletsprojects.com/) (Python web framework)
  - [PyPDF2](https://pypi.org/project/PyPDF2/) for PDF processing
  - [Selenium](https://www.selenium.dev/) for web scraping job listings

- **Database**:
  - (Optional) SQLite/PostgreSQL for user data and resume storage (if implemented in the future).

---

## Installation

### Prerequisites
- Python 3.x
- Pip (Python package manager)

### Steps
1. **Clone the Repository**:
   ```bash
   git clone https://github.com/SaadAnsari123/Job-Hunter.git
   cd Job-Hunter
   ```

2. **Navigate to the Application Directory**:
   ```bash
   cd "Job Hunter/jobhunt"
   ```

3. **Install Required Dependencies**:
   ```bash
   pip install flask PyPDF2 selenium docxtpl python-docx
   ```
   
   Or install from requirements.txt (if available):
   ```bash
   pip install -r requirements.txt
   ```

4. **Run the Application on Localhost**:
   ```bash
   python app.py
   ```

5. **Access the Application**:
   - Open your web browser and navigate to:
   ```
   http://localhost:5000
   ```
   - The application will be running locally and ready to use.

---

## Running the Application

### Local Development
- Start the Flask development server:
  ```bash
  python app.py
  ```
- The app runs on `http://127.0.0.1:5000` by default
- Debug mode is enabled for development
- Press `CTRL+C` in the terminal to stop the server

### Required System Dependencies
- **Python 3.x** installed on your system
- **Firefox Browser** (required for Selenium web scraping feature)
- **GeckoDriver** (Firefox WebDriver for Selenium - optional for full job scraping functionality)

---

## Project Structure
```
Job-Hunter/
├── Job Hunter/
│   ├── jobhunt/
│   │   ├── app.py                 # Main Flask application
│   │   ├── resume_builder/        # Resume builder module
│   │   │   ├── routes.py
│   │   │   ├── templates/
│   │   │   └── templates_docx/
│   │   ├── templates/             # HTML templates
│   │   ├── static/                # CSS, JavaScript, images
│   │   └── uploads/               # User uploaded files
│   └── homepage.py
├── uploads/                        # Global uploads folder
└── README.md
```
