
# AI Resume Analyzer & Job Matcher

An intelligent web application that helps job seekers
analyze their resumes and identify suitable job opportunities.

## Features

- Upload resumes
- PDF, DOCX and TXT file support (backend integration required)
- Resume skill extraction
- Job description comparison
- Job match percentage
- Missing skills identification
- Resume improvement recommendations
- Responsive user interface
- Drag and drop resume upload

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Python Flask (backend integration)
- Machine Learning / NLP (future enhancement)

## Project Structure

AI-Resume-Analyzer/
│
├── index.html
├── style.css
├── script.js
└── README.md

## Installation

### 1. Clone Repository

git clone https://github.com/yourusername/AI-Resume-Analyzer.git

### 2. Open Project

Open the project folder in VS Code.

### 3. Run Application

Open index.html in your browser.

You can also use the VS Code Live Server extension.

## How to Use

1. Open the application.
2. Upload your resume.
3. Enter the target job description.
4. Click Analyze Resume.
5. View detected skills.
6. Check missing skills.
7. Read resume recommendations.

## Important Note

The current frontend demo analyzes TXT resumes only.

PDF and DOCX processing requires a backend such as
Python Flask with PyPDF2 and python-docx.

The displayed match percentage is a basic skill-overlap
score, not an official ATS score.

## Future Enhancements

- AI-powered semantic resume analysis
- User authentication
- Admin dashboard
- MongoDB integration
- Job recommendation engine
- Resume builder
- Downloadable analysis reports

## Author

AI Resume Analyzer & Job Matcher Project

## License

MIT License
