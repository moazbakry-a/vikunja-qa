# Vikunja QA Portfolio

Manual testing, API testing and UI automation of [Vikunja](https://vikunja.io) 2.7.1, an open-source task management web app, run locally with Docker.

**Scope:** login, projects (create, edit, delete) and tasks. See the [test plan](docs/test-plan.md).

## Results

| Test level | Test cases | Passed | Failed |
|---|---:|---:|---:|
| Manual UI testing | 60 | 55 | 5 |
| Manual API testing (Postman) | 65 | 61 | 4 |
| Automated API run (Newman, 15 requests) | 40 assertions | 40 | 0 |
| UI automation (Playwright + pytest) | 20 | 20 | 0 |

Test design techniques: equivalence partitioning, boundary value analysis, state transition and scenario-based testing.

### Manual results by feature

| Feature | Total | Passed | Failed |
|---|---:|---:|---:|
| Login and authentication | 18 | 18 | 0 |
| Projects | 27 | 22 | 5 |
| Tasks | 15 | 15 | 0 |

### API results by feature area

| Feature area | Total | Passed | Failed |
|---|---:|---:|---:|
| Authentication | 20 | 20 | 0 |
| Projects | 23 | 21 | 2 |
| Tasks | 22 | 20 | 2 |

All 4 API failures are the same kind of problem: the API accepts a title made of spaces only, for projects and for tasks.

## Bugs found

| ID | Severity | Summary |
|---|---|---|
| BUG_001 | Medium | A project title can be created or edited to a whitespace-only value |
| BUG_002 | High | Delete, Cancel and Save buttons are unreachable in the "Edit This Project" dialog |
| BUG_003 | High | Delete option is unreachable in the side menu's project settings menu |

Full steps, expected and actual results are in the [bug reports](manual-testing/).

## What is in the repository

| Folder | Content |
|---|---|
| `docs/` | Test plan |
| `manual-testing/` | Manual test cases, execution summary and bug reports (Excel) |
| `api-testing/` | API test cases, Postman collection and environment, Newman report |
| `vikunja-ui-automation/` | Playwright tests in Python, using page objects and components |
| `environment/vikunja/` | Docker Compose file for the application under test |

## How to run

### 1. Start Vikunja

```bash
cd environment/vikunja
cp .env.example .env      # then edit .env with your own values
docker compose up -d
```

Open <http://localhost:3456> and register a test account with username `testing_account`, email `testing_account@example.com` and a password of your choice.

### 2. UI tests

```bash
cd vikunja-ui-automation
python -m venv .venv
source .venv/bin/activate            # Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
playwright install chromium
export VIKUNJA_PASSWORD="your-password"   # PowerShell: $env:VIKUNJA_PASSWORD="your-password"
pytest                                    # add --headed to watch the browser
```

### 3. API tests

Import the collection and environment from `api-testing/` into Postman and set the `password` variable. Or run them from the command line, from the repository root:

```bash
npx newman run api-testing/collections/Vikunja_API_Testing.postman_collection.json \
  -e api-testing/environments/Test.postman_environment.json \
  --env-var "password=your-password"
```
