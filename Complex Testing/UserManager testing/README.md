# User Manager — Automated Testing

Automated testing project for the User Manager web application, built using Python, Playwright, and pytest. The project focuses on validating user management functionality, UI behavior, REST API operations, and integration between the frontend and backend requests.

## Testing Scope

The automated test suite covers three testing levels:

- **UI Testing** — verifying user interactions, interface behavior, and input validation.
- **API Testing** — independently validating REST API endpoints, HTTP methods, and response data.
- **UI/API Integration Testing** — verifying that frontend actions trigger the expected API requests and send correct payloads.

## Testing Stack

- Python
- pytest
- Playwright
- Allure Reports
- allure-pytest

## Test Coverage

The test suite contains **24 automated tests**:

| Test Type | Number of Tests | Description |
|---|---:|---|
| UI Tests | 18 | Verify user interactions, interface behavior, and input validation. |
| API Tests | 4 | Verify API responses and HTTP operations independently of the UI. |
| UI/API Integration Tests | 2 | Verify API requests triggered by UI actions and validate request payloads. |
| **Total** | **24** | |

### Tested Functionality

- **User Fetching** — verifying that user records are loaded and displayed correctly.
- **User Display** — checking names, emails, and city information.
- **User Creation** — validating user creation through the interface and POST requests.
- **User Editing** — checking user information updates and PATCH requests.
- **User Deletion** — verifying user removal and DELETE requests.
- **Input Validation** — checking empty fields and invalid form submissions.
- **API Responses** — validating response status codes and returned user data.
- **Request Payloads** — verifying that frontend actions send the expected data to the API.

## Getting Started

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
```

### 2. Open the project folder

```bash
cd User-Manager
```

### 3. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the application

Start the application using a local development server, such as VS Code Live Server.

### 5. Run automated tests

Run the complete test suite:

```bash
pytest -v
```

## Allure Reports

The project uses Allure to generate interactive HTML reports containing test execution statistics, results, test steps, and failure information.

### 1. Run tests and collect Allure results

```bash
pytest -v --alluredir=allure-results
```

This creates the `allure-results/` directory containing raw test execution data.

### 2. Generate an HTML report

```bash
allure generate allure-results -o allure-report --clean
```

This generates the report inside the `allure-report/` directory.

### 3. Open the report

```bash
allure open allure-report
```

Alternatively, use:

```bash
allure serve allure-results
```

This command generates a temporary report and opens it in the browser automatically.

**Note:** The Allure Python adapter is installed through `requirements.txt`, but Allure Commandline must be installed separately. A compatible Java runtime is also required.

### Allure Report Features

The generated report provides:

- **Overview Dashboard** — total tests, passed, failed, broken, and skipped tests.
- **Test Suites** — test organization and execution results.
- **Behaviors** — test results grouped by epics, features, and stories.
- **Graphs** — visual statistics of test execution.
- **Test Details** — individual test steps, execution time, and failure information.

## Important Directories

| Directory | Purpose |
|---|---|
| `allure-results/` | Raw test execution results. |
| `allure-report/` | Generated HTML report. |

To generate an updated report, run the tests again and use the `allure generate` command with `--clean`.

## Project Structure

```text
User-Manager/
│
├── scripts/
│   ├── api.js
│   ├── addUser.js
│   └── renderUsers.js
│
├── tests/
│   ├── ui/
│   │   └── test_ui.py
│   ├── api/
│   │   └── test_api.py
│   └── integration/
│       └── test_ui_api.py
│
├── conftest.py
├── requirements.txt
└── README.md
```

## Application Under Test

The User Manager application is built with HTML, CSS, and JavaScript and integrates with the JSONPlaceholder REST API.

The application supports:

- Retrieving and displaying user records.
- Creating new users.
- Editing existing user information.
- Deleting users.
- Validating form input.

**API Endpoints Tested:**

| Method | Endpoint | Description |
|---|---|---|
| GET | `/users` | Retrieve users. |
| POST | `/users` | Create a user. |
| PATCH | `/users/{id}` | Update a user. |
| DELETE | `/users/{id}` | Delete a user. |

**Note:** JSONPlaceholder simulates write operations. POST, PATCH, and DELETE requests return simulated responses, but changes are not permanently stored on the server.

## Author

Created as a personal QA automation project to practice Python-based UI testing, API testing, browser automation, request interception, integration testing, and test reporting with Playwright, pytest, and Allure.
