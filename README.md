# CPS 310 Final Project: Recipe & Meal Planner

A Python command-line application for browsing recipes, managing favorite recipes, planning meals for an entire week, and generating grocery lists.

## Features

### Recipe Management
- List all available recipes.
- Search recipes by name.
- Filter recipes by category.
- View recipe details, including ingredients, servings, and preparation and cooking times.
- Add and remove favorite recipes.
- View saved favorite recipes.

### Weekly Meal Planning
- Create a 7-day meal plan from Monday through Sunday.
- Assign recipes to selected weekdays.
- View the weekly meal plan.
- Save and load meal plans using JSON files.

### Grocery List Generation
- Generate a grocery list from the weekly meal plan.
- Combine duplicate ingredients with matching units.
- Keep ingredients with different units separate.
- Sort grocery list items alphabetically.

## Project Files

- `app.py` — Main application and interactive menu.
- `recipe_utils.py` — Recipe, favorites, meal-planning, and grocery-list functions.
- `test_recipe_utils.py` — Automated tests for utility functions.
- `recipes.json` — Recipe data.
- `config.json` — Application configuration.
- `favorites.json` — Saved favorite recipes.
- `meal_plan.json` — Saved weekly meal plan.
- `requirements.txt` — Python dependencies.
- `Dockerfile` — Instructions for building the Docker image.
- `.dockerignore` — Files excluded from the Docker build.
- `.github/workflows/tests.yml` — GitHub Actions automated testing workflow.

## Setup

Python 3.12 or newer is recommended.

### Windows

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

### macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install -r requirements.txt
```

## Run the Application

### Windows

```powershell
python app.py
```

### macOS

```bash
python3 app.py
```

Follow the interactive menu to browse recipes, manage favorites, plan meals, and generate a grocery list.

## Run Tests

Run the automated test suite with pytest.

### Windows

```powershell
python -m pytest -v
```

### macOS

```bash
python3 -m pytest -v
```

The project has **23 automated tests** covering recipe utilities, favorites, weekly meal planning, and grocery-list generation, including boundary and error-handling cases.

## Docker

Build the Docker image from the project directory:

```bash
docker build -t recipe-meal-planner .
```

Run the application inside a container:

```bash
docker run -it --rm recipe-meal-planner
```

Docker must be installed and running before building or running the container.

## Continuous Integration

GitHub Actions automatically runs the pytest test suite when code is pushed to the `main` branch or when a pull request targets `main`.

The workflow is located at:

`.github/workflows/tests.yml`

Successful workflow checks help verify that changes do not break the automated tests.

## Data Files

The application uses local JSON files to store recipe and user data:

- `recipes.json` — Available recipe information.
- `favorites.json` — Saved favorite recipe names.
- `meal_plan.json` — Saved weekly meal plan.

## Development Progress

The three selected project features are implemented:

1. Recipe Favorites
2. 7-Day Meal Planning
3. Grocery List Generation

The project also includes automated testing, Docker support, and GitHub Actions continuous integration.