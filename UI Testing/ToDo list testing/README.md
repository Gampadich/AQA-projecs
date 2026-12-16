# TODO List — Automated UI Testing

Automated UI testing project for the TODO List web application, built using Python, Playwright, and pytest. The project focuses on verifying core application functionality, input validation, task management, and data persistence.

## Testing Scope

The automated test suite covers the main user workflows and application behavior.

### Test Coverage

- **Task Creation** — verifying that new tasks are added correctly.
- **Input Validation** — checking empty input and whitespace handling.
- **Task Completion** — verifying that tasks can be marked as completed.
- **Task Editing** — checking task title updates and edited value validation.
- **Task Deletion** — verifying that tasks are removed correctly.
- **Task Statistics** — validating total, completed, and remaining task counters.
- **Local Storage** — checking task persistence after page reload.

## Technologies

- Python
- pytest
- Playwright
- Allure Reports
- allure-pytest

## Project Structure

```text
TODO-List/
│
├── tests/
│   └── ui_test.py
│
├── conftest.py
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Open the project folder

```bash
cd TODO-List
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Install Playwright browsers

```bash
playwright install chromium
```

### 5. Run automated tests

Run the complete test suite:

```bash
pytest -v
```

## Allure Reports

The project uses Allure to generate detailed test reports containing execution statistics, test results, test steps, and failure information.

### 1. Run tests and collect Allure results

```bash
pytest -v --alluredir=allure-results
```

### 2. Generate an HTML report

```bash
allure generate allure-results -o allure-report --clean
```

### 3. Open the report

```bash
allure open allure-report
```

Alternatively, use:

```bash
allure serve allure-results
```

This command generates a temporary report and opens it in the browser automatically.

**Note:** Allure Commandline must be installed separately from the Python dependencies. Verify the installation with:

```bash
allure --version
```

### Allure Report Features

The generated report provides:

- **Overview Dashboard** — total tests, passed, failed, broken, and skipped tests.
- **Test Suites** — test organization and execution results.
- **Behaviors** — test results grouped by epics, features, and stories.
- **Graphs** — visual statistics of test execution.
- **Test Details** — individual test steps, execution time, and failure information.

## Application Under Test

The TODO List application is built with HTML, CSS, and JavaScript.

Its main functionality includes:

- Adding, editing, completing, and deleting tasks.
- Tracking task statistics.
- Saving tasks in browser Local Storage.
- Restoring saved tasks after page reload.

## Author

Created as a personal QA automation project to practice Python-based UI testing, browser automation, test organization, and reporting with Playwright, pytest, and Allure.
