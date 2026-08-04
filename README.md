# AI Data Automation Lab

A practical engineering portfolio focused on data validation, AI output evaluation, automation, API integration, software quality, and AI-assisted development.

## Overview

`ai-data-automation-lab` is a collection of small, production-oriented tools designed to strengthen and demonstrate skills that are increasingly valuable in modern software engineering.

The repository focuses on combining traditional engineering fundamentals with emerging AI workflows. It is built around practical use cases such as validating structured data, cleaning text, analysing logs, comparing AI-generated responses, testing APIs, and reviewing code produced by coding agents.

The goal is not only to write code, but also to develop strong abilities in system design, testing, debugging, documentation, reliability, and human supervision of AI-generated software.

## Professional Background

This project is developed by a professional with a background in:

* Computer Engineering
* Embedded Systems
* Software Development
* Industrial Software
* C#
* Python
* Flutter
* REST APIs
* Artificial Intelligence
* Hardware–Software Integration
* Testing and Debugging
* Technical Documentation

## Project Goals

The main goals of this repository are to:

* Build practical and reusable automation tools
* Improve Python and software engineering skills
* Strengthen data-quality and validation capabilities
* Learn professional AI-assisted development workflows
* Evaluate and review AI-generated outputs
* Build a visible technical portfolio
* Create assets that can support future employment, freelance work, AI evaluation projects, or digital products
* Develop skills that remain valuable as coding agents become more capable

## Key Skill Areas

This repository will cover the following areas:

### Data Validation

* JSON validation
* CSV validation
* Required-field checks
* Type validation
* Missing-data detection
* Duplicate detection
* Data consistency checks

### Text Processing

* Text cleaning
* Whitespace normalization
* Duplicate-line removal
* Character normalization
* Language-aware processing
* Basic multilingual text analysis

### AI Output Evaluation

* Comparing multiple AI responses
* Detecting instruction-following errors
* Identifying contradictions
* Measuring relevance and clarity
* Evaluating factual consistency
* Reviewing multilingual outputs
* Applying structured evaluation rubrics

### API Engineering

* REST API requests
* JSON response processing
* Error handling
* Authentication basics
* Timeout and retry strategies
* API response validation
* Automated API testing

### Software Quality

* Unit testing
* Integration testing
* Debugging
* Logging
* Exception handling
* Code review
* Refactoring
* Maintainable project structure

### AI-Assisted Software Development

* Writing precise tasks for coding agents
* Reviewing generated code
* Testing agent-generated changes
* Identifying security and reliability risks
* Improving generated implementations
* Documenting human corrections
* Using AI without losing technical understanding

### Embedded and Industrial Data

Future modules may include:

* Sensor-data simulation
* CAN-bus message analysis
* Device-log processing
* Fault detection
* Industrial protocol data
* Machine-state monitoring
* Hardware–software integration examples
* Edge AI concepts

## Planned Tools

The repository may include the following tools:

1. JSON Validator
2. Text Cleaner
3. Duplicate Detector
4. CSV Quality Checker
5. AI Response Comparator
6. Log File Analyser
7. API Response Validator
8. Data Quality Report Generator
9. Multilingual AI Evaluation Tool
10. Sensor Data Simulator
11. Device Fault Detector
12. Coding Agent Review Exercise

## Project Structure

```text
ai-data-automation-lab/
│
├── README.md
├── .gitignore
├── requirements.txt
│
├── scripts/
│   ├── validate_json.py
│   ├── text_cleaner.py
│   ├── duplicate_detector.py
│   ├── csv_quality_checker.py
│   ├── compare_ai_responses.py
│   └── log_analyser.py
│
├── sample_data/
│   ├── response.json
│   ├── messy_text.txt
│   ├── sample_data.csv
│   ├── ai_responses.json
│   └── device_log.txt
│
├── tests/
│   ├── test_validate_json.py
│   ├── test_text_cleaner.py
│   └── test_duplicate_detector.py
│
├── reports/
│   └── example_quality_report.md
│
└── docs/
    ├── architecture.md
    ├── learning_notes.md
    └── agent_review_notes.md
```

The full structure will be created progressively during the programme.

## Technologies

The repository may use:

* Python
* C#
* REST APIs
* JSON
* CSV
* Regular expressions
* Pytest
* FastAPI
* Streamlit
* Git
* GitHub
* GitHub Actions
* AI coding assistants
* Large Language Model APIs

## Getting Started

### Prerequisites

You should have the following installed:

* Python 3.11 or later
* Git
* A code editor such as Visual Studio Code
* A GitHub account

### Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/ai-data-automation-lab.git
cd ai-data-automation-lab
```

Replace `YOUR-USERNAME` with your GitHub username.

### Create a Virtual Environment

On macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

On Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

At the beginning of the project, `requirements.txt` may be empty.

## Usage

Each tool will have its own usage instructions.

Example:

```bash
python scripts/validate_json.py sample_data/response.json
```

Another example:

```bash
python scripts/text_cleaner.py sample_data/messy_text.txt
```

The exact commands will be updated as new tools are added.

## Example Use Cases

### JSON Validation

The validator may check whether a JSON file contains required fields such as:

```json
{
  "title": "Example response",
  "content": "This is sample content.",
  "language": "en",
  "author": "AI system"
}
```

Expected output:

```text
Validation successful.
All required fields are present.
```

If a field is missing:

```text
Validation failed.
Missing required field: language
```

### AI Response Comparison

The AI response comparator may evaluate two responses using criteria such as:

* Accuracy
* Relevance
* Clarity
* Completeness
* Instruction compliance
* Language quality
* Safety

Example result:

```text
Response A score: 22/30
Response B score: 25/30

Recommended response: Response B
Reason: Better instruction compliance and clearer structure.
```

## Testing

Tests will be stored in the `tests` directory.

Run all tests with:

```bash
pytest
```

Run a specific test file with:

```bash
pytest tests/test_validate_json.py
```

Testing is an important part of this repository because coding agents can generate code quickly, but generated code still requires human validation.

## AI-Assisted Development Policy

AI tools may be used to help with:

* Brainstorming
* Code generation
* Refactoring
* Test generation
* Documentation
* Debugging suggestions

However, all AI-generated code should be:

* Reviewed manually
* Tested before acceptance
* Checked for security risks
* Checked for incorrect assumptions
* Compared against the original requirements
* Documented when major corrections are needed

The purpose of using AI is to improve engineering productivity, not to replace technical understanding.

## Learning Method

Each project task should follow this workflow:

1. Understand the problem
2. Define the expected behaviour
3. Design a simple solution
4. Write or generate the first implementation
5. Review the code
6. Test normal and failure cases
7. Improve the implementation
8. Document the result
9. Commit the completed work
10. Record what was learned

## Roadmap

### Phase 1 — Engineering Foundations

* Set up the repository
* Learn professional Git workflows
* Build a JSON validator
* Build a text cleaner
* Build a duplicate detector
* Add error handling
* Add unit tests
* Improve documentation

### Phase 2 — AI Evaluation and Data Quality

* Build an AI response comparator
* Create evaluation rubrics
* Add multilingual evaluation
* Detect instruction-following problems
* Generate quality reports
* Analyse structured AI outputs

### Phase 3 — AI-Assisted Software Engineering

* Use a coding agent for a small feature
* Review generated code
* Identify weaknesses
* Add tests
* Refactor the implementation
* Document human corrections

### Phase 4 — Embedded and Industrial Intelligence

* Simulate sensor data
* Analyse device logs
* Detect abnormal values
* Process CAN-style messages
* Generate fault reports
* Expose data through an API

### Phase 5 — Productisation

* Combine selected tools into one application
* Build a simple interface
* Add API endpoints
* Deploy a demonstration
* Add user documentation
* Collect feedback
* Explore monetisation options

## Monetisation Direction

The skills and assets developed in this repository may support opportunities in:

* AI data evaluation
* AI quality assurance
* Software testing
* Data validation
* API development
* Automation engineering
* Embedded software
* Industrial software
* AI-assisted development
* Multilingual AI review
* Technical freelance platforms
* Digital products
* Developer tools
* Internal business automation

The long-term objective is to create income opportunities that do not depend entirely on direct client outreach.

## Repository Standards

The project aims to follow these standards:

* Clear folder structure
* Small and focused modules
* Descriptive variable names
* Type hints where useful
* Error handling
* Automated tests
* Clear documentation
* Meaningful commit messages
* No secrets committed to Git
* Reproducible examples
* Professional README files

## Commit Convention

Example commit messages:

```text
Day 1 - Initialise project structure
Day 2 - Add text cleaning utility
Day 3 - Add JSON validation
Day 4 - Add validation tests
Day 5 - Improve error handling
Day 6 - Add documentation examples
```

Feature-based commits may also be used:

```text
feat: add JSON schema validation
fix: handle invalid UTF-8 input
test: add missing-field test cases
docs: document text cleaner usage
refactor: simplify validation logic
```

## Security and Privacy

This repository should not contain:

* Passwords
* API keys
* Personal documents
* Confidential company information
* Real customer data
* Private industrial data
* Sensitive personal information

Use `.env` files for local secrets and include `.env` in `.gitignore`.

Example:

```text
OPENAI_API_KEY=your-key-here
```

Never commit the real `.env` file.

## Current Status

The repository is currently in the initial setup phase.

Current focus:

* Project structure
* Documentation
* Git workflow
* Engineering foundations

## Author

**Jessica Nono**

Computer Engineering and Embedded Systems graduate with experience in software development, industrial systems, C#, Python, Flutter, REST APIs, testing, debugging, and artificial intelligence.

## Licence

A licence will be selected later depending on the final use of the repository.

Possible option:

```text
MIT License
```

## Future Vision

The long-term vision is to transform selected tools from this repository into a reliable digital product focused on one of the following areas:

* AI response quality
* Data validation
* Industrial log analysis
* Embedded-device monitoring
* Administrative document readiness
* Developer productivity

The final product should be useful, testable, deployable, and capable of generating income through self-service access rather than constant direct sales outreach.
