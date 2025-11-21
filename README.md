# Academic Essay Evaluation Platform

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.3.3-green.svg)](https://flask.palletsprojects.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![AI](https://img.shields.io/badge/AI-Gemini%201.5%20Pro-orange.svg)](https://ai.google.dev/)

A production-grade, AI-powered web application designed to revolutionize the essay evaluation process in academic institutions. Built for Jain University, this platform leverages Google's Gemini 1.5 Pro model to provide intelligent, multi-dimensional assessment of student submissions, replacing time-intensive manual grading with automated, consistent, and comprehensive evaluation.

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Installation & Setup](#installation--setup)
- [Usage Guide](#usage-guide)
- [Project Structure](#project-structure)
- [Configuration](#configuration)
- [API Integration](#api-integration)
- [Database Schema](#database-schema)
- [Performance Considerations](#performance-considerations)
- [Limitations & Constraints](#limitations--constraints)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Overview

### Problem Statement

Traditional essay evaluation in academic settings is:
- **Time-consuming**: Faculty spend hours manually grading submissions
- **Subjective**: Evaluation consistency varies between graders
- **Resource-intensive**: Large class sizes strain evaluation capacity
- **Feedback-limited**: Detailed, personalized feedback is difficult to scale

### Solution

This platform addresses these challenges by:
- **Automating evaluation** using Google's state-of-the-art Gemini 1.5 Pro AI model
- **Standardizing assessment** across three key dimensions: relevance, coverage, and structure
- **Providing instant feedback** with detailed justifications for scores
- **Generating comprehensive reports** with statistical analysis and PDF export
- **Supporting multiline formatting** for rich text content across all interfaces

### Use Cases

- **Formative Assessment**: Quick feedback on practice essays
- **Summative Evaluation**: Standardized grading for course assignments
- **Self-Assessment**: Students can gauge their performance instantly
- **Comparative Analysis**: Faculty can identify class-wide strengths and weaknesses
- **Academic Research**: Consistent evaluation data for educational studies

---

## Key Features

### 🔐 Role-Based Authentication System
- **Secure user management** with Flask-Login integration
- **Dual role support**: Faculty and Student with distinct permissions
- **Session management**: CSRF protection and secure cookie handling
- **Polymorphic user model**: Extensible design for additional roles

### 👨‍🏫 Faculty Dashboard
- **Question Management**: Create, update, delete, and view essay questions
- **Reference Answers**: Define key answer guidelines for evaluation criteria
- **Submission Tracking**: Monitor student submissions in real-time
- **Batch Evaluation**: Evaluate multiple submissions with a single click
- **Results Visualization**: Interactive charts showing score distributions
- **PDF Report Generation**: Comprehensive reports with formatting preservation
- **API Status Monitoring**: Check Google Gemini API connectivity

### 👩‍🎓 Student Interface
- **Question Browser**: View all available essay questions
- **Submission System**: Submit answers with word count validation
- **Instant Evaluation**: Automatic AI assessment upon submission
- **Feedback Access**: View detailed evaluation results and rankings
- **Progress Tracking**: Monitor evaluated submissions and scores
- **Guest Submission**: Simplified submission flow for non-registered users

### 🤖 AI-Powered Evaluation Engine
- **Multi-dimensional Assessment**: Evaluates essays on three criteria:
  - **Relevance**: Alignment with question requirements and reference answer
  - **Coverage**: Completeness of key points and topic comprehension
  - **Structure**: Coherence, clarity, and organization of ideas
- **Normalized Scoring**: Scales evaluations to match question's maximum marks
- **Automatic Ranking**: Orders submissions by total score
- **Detailed Feedback**: AI-generated justifications for each criterion
- **Error Handling**: Graceful degradation when API is unavailable

### 📊 Data Visualization
- **Chart.js Integration**: Interactive score distribution charts
- **Average Score Tracking**: Class-wide performance metrics
- **Criterion Breakdown**: Visual representation of rubric components
- **Comparative Analytics**: Identify high and low performers

### 📄 Advanced Text Formatting
- **Multiline Support**: Preserves paragraph breaks and formatting
- **Newline Rendering**: Converts line breaks to HTML in templates
- **PDF Formatting**: Maintains text structure in generated reports
- **Rich Text Display**: Enhanced readability across all interfaces

### 📑 PDF Report Generation
- **Professional Layout**: Clean, organized report structure with ReportLab
- **Complete Data**: Includes questions, submissions, evaluations, and statistics
- **Formatted Content**: Preserves multiline text and paragraph structure
- **Institutional Branding**: Optional logo integration
- **Statistical Summary**: Average, highest, and lowest scores

### 🗄️ Flexible Database Support
- **SQLite**: Lightweight development database
- **PostgreSQL**: Production-grade relational database
- **Seamless Migration**: Environment-based configuration switching
- **Connection Pooling**: Optimized database performance
- **ORM Integration**: SQLAlchemy for database abstraction

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Client Layer                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Faculty    │  │   Student    │  │    Guest     │          │
│  │  Dashboard   │  │  Dashboard   │  │   Browser    │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
└─────────┼──────────────────┼──────────────────┼─────────────────┘
          │                  │                  │
          └──────────────────┴──────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Presentation Layer (Flask)                    │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Auth       │  │   Faculty    │  │   Student    │          │
│  │  Blueprint   │  │  Blueprint   │  │  Blueprint   │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
└─────────┼──────────────────┼──────────────────┼─────────────────┘
          │                  │                  │
          └──────────────────┴──────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Business Logic Layer                        │
│  ┌──────────────────────┐      ┌─────────────────────┐          │
│  │  Evaluation Service  │      │  PDF Generator      │          │
│  │  (Gemini AI)         │      │  (ReportLab)        │          │
│  └──────────────────────┘      └─────────────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                       Data Access Layer                          │
│  ┌──────────────────────────────────────────────────┐           │
│  │           SQLAlchemy ORM (Models)                │           │
│  │  ┌──────┐  ┌──────────┐  ┌──────────┐           │           │
│  │  │ User │  │ Question │  │Submission│           │           │
│  │  └──┬───┘  └──────────┘  └──────────┘           │           │
│  │     │                                            │           │
│  │  ┌──┴──────┬──────────┐  ┌──────────┐           │           │
│  │  │Faculty  │ Student  │  │Evaluation│           │           │
│  │  └─────────┴──────────┘  └──────────┘           │           │
│  └──────────────────────────────────────────────────┘           │
└─────────────────────────────────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Persistence Layer                           │
│         ┌──────────────┐         ┌──────────────┐               │
│         │   SQLite     │   OR    │ PostgreSQL   │               │
│         │ (Development)│         │ (Production) │               │
│         └──────────────┘         └──────────────┘               │
└─────────────────────────────────────────────────────────────────┘

                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                     External Services                            │
│               ┌──────────────────────────────┐                   │
│               │  Google Gemini 1.5 Pro API   │                   │
│               │  (AI Evaluation Engine)      │                   │
│               └──────────────────────────────┘                   │
└─────────────────────────────────────────────────────────────────┘
```

### Request Flow

1. **User Interaction**: Client sends HTTP request to Flask application
2. **Routing**: Blueprint routes request to appropriate handler
3. **Authentication**: Flask-Login verifies user identity and permissions
4. **CSRF Protection**: Flask-WTF validates form tokens
5. **Business Logic**: Service layer processes request (evaluation, PDF generation)
6. **Data Access**: SQLAlchemy ORM interacts with database
7. **External API**: Gemini AI processes evaluation requests
8. **Response**: Template rendering with Jinja2, data serialization, or file download

### Design Patterns

- **Blueprint Pattern**: Modular route organization by feature domain
- **Service Layer Pattern**: Separation of business logic from request handling
- **Repository Pattern**: Database abstraction through SQLAlchemy ORM
- **Polymorphic Inheritance**: User role specialization (Faculty/Student)
- **Template Method Pattern**: Base template inheritance for consistent UI

---

## Technology Stack

### Backend Framework
- **Flask 2.3.3**: Lightweight WSGI web application framework
- **Werkzeug 2.3.7**: WSGI utility library and Flask dependency
- **Gunicorn 23.0.0**: Production WSGI HTTP server

### Database & ORM
- **SQLAlchemy 2.0.23**: Python SQL toolkit and ORM
- **Flask-SQLAlchemy 3.1.1**: Flask extension for SQLAlchemy
- **psycopg2-binary 2.9.9**: PostgreSQL adapter for Python
- **SQLite**: Built-in Python database for development

### Authentication & Security
- **Flask-Login 0.6.2**: User session management
- **Flask-WTF 1.2.1**: Form handling with CSRF protection
- **WTForms 3.1.0**: Form validation library
- **email-validator 2.1.0**: Email address validation

### AI Integration
- **google-generativeai 0.3.1**: Google Gemini API Python client

### Document Generation
- **ReportLab 4.0.8**: PDF generation library with advanced formatting

### Configuration Management
- **python-dotenv 1.0.0**: Environment variable management

### Frontend Technologies
- **HTML5**: Semantic markup
- **CSS3**: Custom styling with dark theme
- **JavaScript (ES6+)**: Interactive features and real-time validation
- **Bootstrap 5**: Responsive UI framework
- **Chart.js**: Data visualization library
- **AOS (Animate On Scroll)**: Scroll-triggered animations

---

## Installation & Setup

### Prerequisites

Ensure the following are installed on your system:

- **Python 3.8 or higher** ([Download](https://www.python.org/downloads/))
- **pip** (Python package manager, included with Python 3.4+)
- **Git** (for cloning the repository)
- **PostgreSQL** (optional, for production deployment)
- **Google Gemini API Key** ([Get API Key](https://ai.google.dev/))

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/essay-evaluation-platform.git
cd essay-evaluation-platform
```

### Step 2: Create Virtual Environment

Creating a virtual environment isolates project dependencies:

```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

You should see `(venv)` in your terminal prompt indicating the virtual environment is active.

### Step 3: Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

**Dependencies Installed:**
- Flask and extensions (Login, SQLAlchemy, WTF)
- Google Generative AI SDK
- ReportLab for PDF generation
- PostgreSQL adapter (psycopg2-binary)
- Gunicorn production server
- Email validation utilities

### Step 4: Configure Environment Variables

Create a `.env` file in the project root directory:

```bash
touch .env  # On Windows: type nul > .env
```

Add the following configuration:

```env
# Database Configuration
# For local development (SQLite)
DATABASE_URL=sqlite:///essay_evaluation.db

# For production (PostgreSQL)
# DATABASE_URL=postgresql://username:password@localhost:5432/essay_evaluation

# Google Gemini API Key (REQUIRED)
GOOGLE_API_KEY=your_actual_gemini_api_key_here

# Flask Session Secret (generate a secure random string)
SESSION_SECRET=your_secure_random_secret_key_here
```

**Generating a Secure Secret Key:**

```python
# Run in Python shell
import secrets
print(secrets.token_hex(32))
```

### Step 5: Initialize the Database

The application automatically creates database tables on first run, but you can manually initialize:

```bash
python
>>> from app import app, db
>>> with app.app_context():
...     db.create_all()
...     print("Database initialized successfully!")
>>> exit()
```

### Step 6: Run the Application

#### Development Mode

```bash
python main.py
```

The application will start on `http://localhost:5000` with debug mode enabled.

#### Production Mode

```bash
gunicorn --bind 0.0.0.0:5000 --workers=4 main:app
```

**Production Recommendations:**
- Use `--workers=2*CPU_COUNT + 1` for optimal performance
- Enable access logs: `--access-logfile access.log`
- Set timeout: `--timeout 120` (important for AI evaluation requests)
- Use reverse proxy (Nginx/Apache) for SSL and static file serving

### Step 7: Create Initial Accounts

Navigate to `http://localhost:5000` and:

1. **Register a Faculty Account**:
   - Click "Register"
   - Select "Faculty" role
   - Provide username, email, and password

2. **Register a Student Account**:
   - Click "Register"
   - Select "Student" role
   - Provide username, email, and password

### Deployment on Replit

This project is configured for easy deployment on Replit:

1. Import the repository into Replit
2. Configure Secrets in the Replit interface:
   - `DATABASE_URL`: Automatically provided by Replit PostgreSQL
   - `GOOGLE_API_KEY`: Your Gemini API key
   - `SESSION_SECRET`: Generate a secure random string
3. Click "Run" - the application will automatically start

**Replit Configuration:**
- The `.replit` file defines the run command
- PostgreSQL database is automatically provisioned
- Environment variables are loaded from Secrets

---

## Usage Guide

### For Faculty Members

#### 1. Creating Essay Questions

1. Navigate to **Faculty Dashboard**
2. Click **"Create New Question"**
3. Fill in the form:
   - **Question Text**: The essay prompt (supports multiple paragraphs)
   - **Key Answer**: Reference solution with expected content
   - **Word Limit**: Maximum words allowed (50-2000)
   - **Maximum Marks**: Score ceiling (10-100)
4. Click **"Create Question"**

**Best Practices:**
- Provide clear, unambiguous question prompts
- Include comprehensive key answers covering all expected points
- Set realistic word limits based on question complexity
- Align maximum marks with course grading rubric

#### 2. Managing Questions

- **View Questions**: All created questions appear on the dashboard with submission counts
- **Update Question**: Click question title → "Edit" button
- **Delete Question**: Click "Delete" (warning: removes all associated submissions)
- **View Submissions**: Click question title to see all student submissions

#### 3. Evaluating Submissions

**Automatic Evaluation (Recommended):**
1. Navigate to question details page
2. Click **"Evaluate Submissions"** button
3. Wait for AI processing (10-15 seconds per submission)
4. View results on the Results page

**Manual Evaluation:**
- Currently not supported (future enhancement)

#### 4. Viewing Results

The Results page displays:
- **Ranked Leaderboard**: Students ordered by total score
- **Score Breakdown**: Relevance, Coverage, Structure scores for each submission
- **Average Scores Chart**: Visual representation of class performance
- **Statistical Summary**: Average, highest, and lowest scores
- **Individual Feedback**: AI-generated justifications for each student

#### 5. Generating PDF Reports

1. Navigate to Results page for a question
2. Click **"Generate PDF Report"**
3. PDF downloads automatically with comprehensive data:
   - Question details and reference answer
   - Student rankings and scores
   - Complete submissions with AI feedback
   - Statistical analysis

#### 6. Monitoring API Status

1. Navigate to **Faculty Dashboard**
2. Click **"Check API Status"**
3. View connection status and error messages if any

### For Students

#### 1. Browsing Questions

- Navigate to **Student Dashboard**
- View all available essay questions
- See word limits, maximum marks, and submission counts
- Check submission status (available/submitted/evaluated)

#### 2. Submitting Answers

**Registered Students:**
1. Click on a question from the dashboard
2. Click **"Submit Answer"**
3. Write your essay in the text area
   - Word count updates in real-time
   - Supports multiple paragraphs
   - Maximum word limit enforced
4. Click **"Submit Answer"**
5. Receive instant evaluation and ranking

**Guest Submission:**
1. Click on a question (without logging in)
2. Click **"Submit Answer"**
3. Provide name and email
4. Write and submit essay
5. View results immediately (temporary account created)

**Submission Guidelines:**
- Stay within word limit to avoid rejection
- Write at least 10 words (minimum threshold)
- Use proper paragraph formatting
- Address all aspects of the question
- Proofread before submission

#### 3. Viewing Results

**Individual Results:**
- Navigate to **"My Results"** from dashboard
- View all evaluated submissions
- See detailed score breakdown:
  - Relevance Score (0-100)
  - Coverage Score (0-100)
  - Structure Score (0-100)
  - Total Score (scaled to question's max marks)
  - Rank among all submissions
  - AI-generated feedback

**Understanding Scores:**
- **Relevance**: How well your answer addresses the question and aligns with expected content
- **Coverage**: Completeness of key points and depth of understanding
- **Structure**: Organization, coherence, clarity, and writing quality
- **Total Score**: Weighted average scaled to question's maximum marks

#### 4. Improving Performance

Based on AI feedback:
- **Low Relevance**: Re-read question carefully, align answer with requirements
- **Low Coverage**: Include more key points, expand on important concepts
- **Low Structure**: Improve organization, use clear paragraphs, enhance coherence

---

## Project Structure

```
essay-evaluation-platform/
│
├── app.py                      # Flask application factory and configuration
├── main.py                     # Application entry point
├── models.py                   # Database models (User, Faculty, Student, Question, Submission, Evaluation)
├── forms.py                    # WTForms definitions for all forms
├── requirements.txt            # Python dependencies
├── .env                        # Environment variables (not in version control)
├── .gitignore                  # Git ignore patterns
├── README.md                   # This file
│
├── routes/                     # Blueprint modules for routing
│   ├── __init__.py             # Blueprint registration
│   ├── auth.py                 # Authentication routes (login, register, logout)
│   ├── faculty.py              # Faculty-specific routes (dashboard, questions, evaluation)
│   └── student.py              # Student-specific routes (dashboard, submission, results)
│
├── services/                   # Business logic layer
│   ├── __init__.py             # Service module initialization
│   ├── evaluation.py           # Gemini AI integration for essay evaluation
│   └── pdf_generator.py        # ReportLab PDF generation service
│
├── templates/                  # Jinja2 HTML templates
│   ├── base.html               # Base template with navigation and common elements
│   │
│   ├── auth/                   # Authentication templates
│   │   ├── login.html          # Login page
│   │   └── register.html       # Registration page
│   │
│   ├── faculty/                # Faculty interface templates
│   │   ├── dashboard.html      # Faculty dashboard with questions list
│   │   ├── create_question.html# Question creation/editing form
│   │   ├── view_question.html  # Question details with submissions
│   │   ├── results.html        # Evaluation results with charts
│   │   └── api_status.html     # API connectivity status page
│   │
│   └── student/                # Student interface templates
│       ├── dashboard.html      # Student dashboard with available questions
│       ├── view_question.html  # Question details before submission
│       ├── submit_answer.html  # Answer submission form
│       ├── register_temp.html  # Guest user information form
│       └── results.html        # Student's evaluation results
│
├── static/                     # Static assets
│   ├── assets/                 # Images, icons, logos
│   │   └── jain_university_logo.svg
│   │
│   ├── css/                    # Custom stylesheets
│   │   └── style.css           # Main stylesheet with dark theme
│   │
│   └── js/                     # JavaScript files
│       └── main.js             # Interactive features and validations
│
└── instance/                   # Instance-specific files (created automatically)
    └── essay_evaluation.db     # SQLite database (development)
```

### Key Files Explained

- **app.py**: Application factory, database initialization, CSRF protection, login manager setup
- **models.py**: SQLAlchemy ORM models with polymorphic User inheritance
- **forms.py**: FlaskForm classes with validators for all user inputs
- **services/evaluation.py**: Core AI evaluation logic using Gemini API
- **services/pdf_generator.py**: PDF report generation with ReportLab
- **routes/*.py**: Request handlers organized by feature domain (auth, faculty, student)
- **templates/base.html**: Master template with navigation, flash messages, and common layout
- **static/css/style.css**: Custom dark theme with animations and responsive design

---

## Configuration

### Environment Variables

| Variable | Description | Default | Required |
|----------|-------------|---------|----------|
| `DATABASE_URL` | Database connection string | `sqlite:///essay_evaluation.db` | No |
| `GOOGLE_API_KEY` | Google Gemini API key | None | **Yes** |
| `SESSION_SECRET` | Flask session secret key | `dev-secret-key` | **Yes** (production) |

### Database Configuration

**SQLite (Development):**
```env
DATABASE_URL=sqlite:///essay_evaluation.db
```
- Single file database
- No additional setup required
- Suitable for development and testing
- Not recommended for production

**PostgreSQL (Production):**
```env
DATABASE_URL=postgresql://username:password@host:port/database
```
- Requires PostgreSQL server installation
- Better performance and concurrency
- Supports connection pooling
- Recommended for production

**Connection Pool Settings:**
```python
# In app.py
SQLALCHEMY_ENGINE_OPTIONS = {
    "pool_recycle": 300,      # Recycle connections every 5 minutes
    "pool_pre_ping": True,    # Verify connections before use
}
```

### Flask Configuration

Key settings in `app.py`:

```python
app.secret_key = os.environ.get("SESSION_SECRET", "dev-secret-key")
app.config["SQLALCHEMY_TRACK_MODIFICATIONS"] = False
```

**Production Settings:**
- Set `SESSION_SECRET` to a strong random value
- Use HTTPS for secure cookie transmission
- Enable error logging to file
- Configure reverse proxy headers with `ProxyFix`

---

## API Integration

### Google Gemini 1.5 Pro API

#### Obtaining API Key

1. Visit [Google AI Studio](https://ai.google.dev/)
2. Sign in with your Google account
3. Navigate to **API Keys** section
4. Click **"Create API Key"**
5. Copy the generated key
6. Add to `.env` file: `GOOGLE_API_KEY=your_key_here`

#### API Usage

The `services/evaluation.py` module handles all Gemini API interactions:

```python
import google.generativeai as genai

genai.configure(api_key=GOOGLE_API_KEY)
model = genai.GenerativeModel('gemini-1.5-pro')
response = model.generate_content(prompt)
```

#### Evaluation Prompt Structure

The system constructs a detailed prompt for each submission:

```
Given a reference answer and a student's response, evaluate the submission
on a scale of 0-100 based on three criteria:

1) Relevance to the question and alignment with the reference answer
2) Coverage of key points and completeness relative to the reference
3) Structure, coherence, and clarity of expression

Question: [question text]
Reference answer: [key answer]
Student's response: [submission text]

Provide your evaluation in this exact format:
Relevance score: [0-100]
Coverage score: [0-100]
Structure score: [0-100]
Total score: [0-100]
Feedback: [brief justification for each criterion]
```

#### Response Parsing

The application parses the AI response to extract:
- Individual criterion scores (relevance, coverage, structure)
- Total score (scaled to question's maximum marks)
- Detailed feedback text

#### Error Handling

Robust error handling for API issues:
- **API Key Missing**: User-friendly error message, evaluation skipped
- **Network Errors**: Transaction rollback, error logged
- **Invalid Response**: Parsing errors caught and logged
- **Rate Limiting**: Graceful degradation (future enhancement: retry logic)

#### Cost Considerations

- Gemini 1.5 Pro is billed per 1,000 characters of input/output
- Average evaluation: ~500 characters input, ~200 characters output
- Estimated cost: $0.01-0.02 per evaluation
- For 100 students: ~$1-2 per assignment

**Free Tier:**
- Google AI Studio provides free tier for testing
- 60 requests per minute rate limit

---

## Database Schema

### Entity-Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                            User                                  │
├─────────────────────────────────────────────────────────────────┤
│ PK │ id          : Integer                                       │
│    │ username    : String(64) UNIQUE NOT NULL                    │
│    │ email       : String(120) UNIQUE NOT NULL                   │
│    │ password_hash : String(256) NOT NULL                        │
│    │ role        : String(10) NOT NULL [faculty, student]        │
│    │ created_at  : DateTime DEFAULT utcnow                       │
└────┬────────────────────────────────────────────┬────────────────┘
     │ Polymorphic Base (Single Table Inheritance)│
     │                                            │
┌────▼──────────────────────┐          ┌────────▼────────────────┐
│       Faculty              │          │       Student           │
├────────────────────────────┤          ├─────────────────────────┤
│ PK │ id : Integer FK(User)│          │ PK │ id : Integer FK(User)│
│    │ department : String   │          └─────┬───────────────────┘
└────┬───────────────────────┘                │
     │ 1                                      │ 1
     │ creates                                │ makes
     │ *                                      │ *
┌────▼───────────────────────────────────────┐│
│              Question                       ││
├────────────────────────────────────────────┤│
│ PK │ id         : Integer                  ││
│ FK │ faculty_id : Integer                  ││
│    │ text       : Text NOT NULL            ││
│    │ key_answer : Text NOT NULL            ││
│    │ word_limit : Integer NOT NULL         ││
│    │ max_marks  : Integer NOT NULL         ││
│    │ created_at : DateTime DEFAULT utcnow  ││
└────┬───────────────────────────────────────┘│
     │ 1                                      │
     │ has                                    │
     │ *                                      │
     │         ┌──────────────────────────────┘
     │         │
┌────▼─────────▼──────────────────────────────┐
│             Submission                       │
├──────────────────────────────────────────────┤
│ PK │ id          : Integer                  │
│ FK │ student_id  : Integer                  │
│ FK │ question_id : Integer                  │
│    │ answer_text : Text NOT NULL            │
│    │ word_count  : Integer NOT NULL         │
│    │ submitted_at: DateTime DEFAULT utcnow  │
└────┬─────────────────────────────────────────┘
     │ 1
     │ has
     │ 1
┌────▼─────────────────────────────────────────┐
│             Evaluation                        │
├───────────────────────────────────────────────┤
│ PK │ id              : Integer               │
│ FK │ submission_id   : Integer UNIQUE        │
│    │ relevance_score : Float NOT NULL        │
│    │ coverage_score  : Float NOT NULL        │
│    │ structure_score : Float NOT NULL        │
│    │ total_score     : Float NOT NULL        │
│    │ rank            : Integer               │
│    │ feedback        : Text                  │
│    │ evaluated_at    : DateTime DEFAULT utcnow│
└───────────────────────────────────────────────┘
```

### Model Relationships

**User → Faculty/Student (Polymorphic Inheritance):**
- Single table inheritance with `role` discriminator
- Faculty and Student inherit all User attributes
- Allows role-specific attributes (e.g., Faculty.department)

**Faculty → Question (One-to-Many):**
- One faculty member can create multiple questions
- `faculty_id` foreign key establishes relationship
- Cascade delete: deleting faculty deletes their questions

**Student → Submission (One-to-Many):**
- One student can make multiple submissions (for different questions)
- `student_id` foreign key establishes relationship

**Question → Submission (One-to-Many):**
- One question can have multiple student submissions
- Maximum 5 submissions enforced in application logic
- `question_id` foreign key establishes relationship

**Submission → Evaluation (One-to-One):**
- Each submission has exactly one evaluation
- `submission_id` foreign key with UNIQUE constraint
- Cascade delete: deleting submission deletes evaluation

### Indexes

Automatically created by SQLAlchemy for:
- Primary keys (all `id` columns)
- Unique constraints (`username`, `email`, `submission_id` in Evaluation)
- Foreign keys (for join optimization)

**Recommended Additional Indexes (for large datasets):**
```sql
CREATE INDEX idx_submission_question ON submission(question_id);
CREATE INDEX idx_submission_student ON submission(student_id);
CREATE INDEX idx_evaluation_score ON evaluation(total_score DESC);
```

---

## Performance Considerations

### AI Evaluation Performance

**Processing Time:**
- **Single submission**: 10-15 seconds
- **Batch of 10 submissions**: 100-150 seconds (sequential)
- **Bottleneck**: Gemini API response time (network + AI processing)

**Optimization Strategies:**
- **Asynchronous Processing**: Use Celery for background task queue (future enhancement)
- **Batch Requests**: Group multiple evaluations in single API call (if supported by API)
- **Caching**: Store evaluation results, re-evaluate only on submission changes
- **Rate Limiting**: Respect API quotas (currently 60 req/min for free tier)

### Database Performance

**Current Limitations:**
- SQLite single-writer bottleneck under high concurrency
- No connection pooling in SQLite

**Production Optimizations:**
- **PostgreSQL**: Enables connection pooling and concurrent writes
- **Query Optimization**: Use `join()` to avoid N+1 queries
- **Pagination**: Limit results for large question lists (future enhancement)
- **Lazy Loading**: SQLAlchemy `lazy='dynamic'` for relationships

**Example Query Optimization:**
```python
# Inefficient (N+1 query problem)
for submission in submissions:
    student = submission.student  # Triggers separate query

# Efficient (single query with join)
submissions = Submission.query.options(
    joinedload(Submission.student)
).filter_by(question_id=question_id).all()
```

### Scalability Estimates

**Current Architecture:**
- **Faculty**: 10-50 concurrent users (no bottlenecks)
- **Students**: 50-100 concurrent submissions (SQLite limit)
- **Evaluations**: 100-500 per day (API rate limit)

**With Optimizations (PostgreSQL + Celery):**
- **Faculty**: 100+ concurrent users
- **Students**: 500+ concurrent submissions
- **Evaluations**: 5,000+ per day

---

## Limitations & Constraints

### Functional Limitations

1. **Submission Cap**: Maximum 5 submissions per question
   - **Rationale**: Prevents database bloat, encourages thoughtful submissions
   - **Workaround**: Faculty can delete submissions to free slots

2. **Single Submission per Student**: Each student can submit once per question
   - **Rationale**: Simplifies evaluation and prevents spam
   - **Workaround**: Students can register multiple accounts (not recommended)

3. **No Manual Grading**: Faculty cannot manually adjust AI-generated scores
   - **Rationale**: Current version focuses on automated evaluation
   - **Future Enhancement**: Hybrid evaluation with manual override

4. **Fixed Evaluation Criteria**: Three criteria (relevance, coverage, structure) are hardcoded
   - **Rationale**: Standardized assessment across all questions
   - **Future Enhancement**: Custom rubrics per question

5. **No Plagiarism Detection**: System doesn't check for copied content
   - **Rationale**: Outside scope of initial release
   - **Future Enhancement**: Integration with plagiarism detection APIs

### Technical Constraints

1. **API Dependency**: Requires active Google Gemini API key
   - **Impact**: Platform unusable without valid API credentials
   - **Mitigation**: Clear error messages, API status check page

2. **Processing Time**: 10-15 seconds per evaluation
   - **Impact**: Faculty must wait for batch evaluations to complete
   - **Mitigation**: Progress indicators (future enhancement)

3. **SQLite Concurrency**: Development database has write contention under load
   - **Impact**: Potential errors with 10+ concurrent submissions
   - **Mitigation**: Use PostgreSQL in production

4. **No Real-Time Updates**: Results page requires manual refresh
   - **Impact**: Faculty must reload page to see new evaluations
   - **Mitigation**: WebSocket integration (future enhancement)

5. **Character Limits**: Very long submissions (10,000+ words) may hit API limits
   - **Impact**: Evaluation failures for extremely verbose answers
   - **Mitigation**: Enforce reasonable word limits (50-2000)

### Security Considerations

1. **Password Storage**: Passwords hashed with Werkzeug's `generate_password_hash`
   - **Note**: Uses PBKDF2 by default (secure but not bcrypt)

2. **CSRF Protection**: All forms protected with Flask-WTF CSRF tokens
   - **Limitation**: API endpoints not currently supported (no REST API)

3. **SQL Injection**: SQLAlchemy ORM prevents SQL injection
   - **Note**: All database queries use parameterized statements

4. **XSS Protection**: Template auto-escaping enabled by default
   - **Limitation**: Multiline text uses manual `nl2br` filter (safe)

5. **Session Security**: Secure cookies require HTTPS in production
   - **Configuration Required**: Set `SESSION_COOKIE_SECURE = True`

---

## Troubleshooting

### Common Issues

#### 1. Application Won't Start

**Symptom:** `ModuleNotFoundError: No module named 'flask'`

**Solution:**
```bash
# Ensure virtual environment is activated
source venv/bin/activate  # macOS/Linux
venv\Scripts\activate     # Windows

# Reinstall dependencies
pip install -r requirements.txt
```

---

**Symptom:** `sqlalchemy.exc.OperationalError: (sqlite3.OperationalError) unable to open database file`

**Solution:**
```bash
# Check file permissions
chmod 644 essay_evaluation.db  # Ensure writable

# Or delete and recreate database
rm essay_evaluation.db
python
>>> from app import app, db
>>> with app.app_context():
...     db.create_all()
```

---

#### 2. API Evaluation Failures

**Symptom:** `ValueError: GOOGLE_API_KEY is not set in environment variables`

**Solution:**
1. Verify `.env` file exists in project root
2. Ensure `GOOGLE_API_KEY=your_key` is present
3. Restart the application to load new environment variables
4. Test API status at `/faculty/api_status`

---

**Symptom:** `API Error: 403 Forbidden` or `Invalid API key`

**Solution:**
1. Verify API key is valid at [Google AI Studio](https://ai.google.dev/)
2. Check key has necessary permissions (Generative AI API enabled)
3. Ensure no extra whitespace in `.env` file: `GOOGLE_API_KEY=key` (not `GOOGLE_API_KEY= key`)

---

**Symptom:** `API Error: 429 Too Many Requests`

**Solution:**
- You've exceeded rate limits (60 requests/minute on free tier)
- Wait 1 minute and retry
- Consider upgrading to paid tier for higher limits
- Implement request throttling (future enhancement)

---

#### 3. Database Issues

**Symptom:** `IntegrityError: UNIQUE constraint failed: user.email`

**Solution:**
- Email already registered in database
- Use different email or login with existing account
- To reset: delete `essay_evaluation.db` and restart (loses all data)

---

**Symptom:** `OperationalError: database is locked`

**Solution:**
- SQLite concurrency issue (multiple simultaneous writes)
- Close any open database connections
- Use PostgreSQL for production to avoid this issue
- Retry the operation

---

#### 4. Template Rendering Issues

**Symptom:** `jinja2.exceptions.UndefinedError: 'question' is undefined`

**Solution:**
- Route handler not passing required variable to template
- Check route function returns all variables used in template
- Review recent code changes in `routes/*.py`

---

#### 5. Form Validation Errors

**Symptom:** "Your answer exceeds the word limit"

**Solution:**
- Count words in your submission
- Ensure it's within the question's word limit
- Remove extra content and resubmit

---

**Symptom:** CSRF token validation failure

**Solution:**
```bash
# Clear browser cookies for localhost
# Restart Flask application
python main.py
```

---

### Debug Mode

Enable detailed error messages during development:

```bash
# In main.py, debug=True is already set
python main.py
```

**Warning:** Never enable debug mode in production (exposes sensitive information)

---

### Logging

Application logs are output to console. To save logs:

```bash
# Redirect to file
python main.py > app.log 2>&1

# Or use Gunicorn logging
gunicorn --bind 0.0.0.0:5000 --access-logfile access.log --error-logfile error.log main:app
```

---

## Contributing

Contributions are welcome! Please follow these guidelines:

### Reporting Issues

1. Check existing [GitHub Issues](https://github.com/yourusername/essay-evaluation-platform/issues)
2. Create new issue with:
   - Clear description of problem
   - Steps to reproduce
   - Expected vs. actual behavior
   - Environment details (OS, Python version, etc.)

### Submitting Pull Requests

1. **Fork the repository**
2. **Create a feature branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Make your changes**:
   - Follow PEP 8 style guide
   - Add comments for complex logic
   - Update documentation if needed
4. **Test thoroughly**:
   - Ensure all existing functionality works
   - Add unit tests for new features
5. **Commit with clear messages**:
   ```bash
   git commit -m "Add feature: description of feature"
   ```
6. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```
7. **Open Pull Request** on GitHub

### Code Style

- **Python**: Follow PEP 8 (use `flake8` or `black` for linting)
- **JavaScript**: Follow Airbnb style guide
- **HTML/CSS**: Use semantic markup, BEM naming convention

### Development Setup

```bash
# Install development dependencies
pip install pytest pytest-flask black flake8

# Run tests
pytest

# Check code style
flake8 .
black --check .
```

---

## License

This project is licensed under the **MIT License**.

```
MIT License

Copyright (c) 2024 Jain University

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## Acknowledgments

### Developed For
**Jain University** - Enhancing academic evaluation processes through AI-powered automation

### Technologies
- **Google Gemini 1.5 Pro**: State-of-the-art AI evaluation engine
- **Flask**: Lightweight and flexible web framework
- **SQLAlchemy**: Powerful ORM for database abstraction
- **ReportLab**: Professional PDF generation
- **Bootstrap**: Responsive UI framework
- **Chart.js**: Beautiful data visualizations

### Contributors
- **Project Lead**: [Your Name]
- **Development Team**: Jain University Computer Science Department
- **AI Integration**: Google Generative AI team

### Resources
- [Flask Documentation](https://flask.palletsprojects.com/)
- [SQLAlchemy Documentation](https://docs.sqlalchemy.org/)
- [Google AI Studio](https://ai.google.dev/)
- [ReportLab User Guide](https://www.reportlab.com/docs/reportlab-userguide.pdf)

---

## Support & Contact

For questions, issues, or feedback:

- **GitHub Issues**: [Create an issue](https://github.com/yourusername/essay-evaluation-platform/issues)
- **Email**: support@example.com
- **Documentation**: [Wiki](https://github.com/yourusername/essay-evaluation-platform/wiki)

---

## Roadmap

See [ENHANCEMENTS.md](ENHANCEMENTS.md) for planned features and improvements.

---

**Built with ❤️ for education**
