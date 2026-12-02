# CPS 310 Final Project Reflection
## Recipe & Meal Planner

### 1. Project Overview

For my CPS 310 final project, I developed a Recipe & Meal Planner application using Python. The purpose of the application is to help users browse recipes, manage favorite recipes, organize meals throughout the week, and generate grocery lists from their meal plans.

The application uses a command-line interface and JSON files to store recipe and user data.

### 2. Features Selected

The three features selected for this project were:

1. Recipe Favorites
2. 7-Day Meal Planning
3. Grocery List Generation

### 3. Features Implemented

I successfully implemented all three selected features.

**Recipe Favorites**

Users can add recipes to their favorites, remove recipes from their favorites, and view their saved favorite recipes. Favorite information is stored in a JSON file so it can be loaded again when the application restarts.

**7-Day Meal Planning**

Users can assign recipes to individual days of the week, from Monday through Sunday. The application displays the complete weekly meal plan and saves it in a JSON file. I tested that the meal plan remains available after restarting the application.

**Grocery List Generation**

Users can generate a grocery list based on the recipes in their weekly meal plan. The application combines ingredients when their names and units match, adds their quantities together, and keeps ingredients with different units separate. The grocery list is displayed in alphabetical order.

### 4. GitHub and Development Process

I used Git and GitHub to organize my development work and track progress.

I created issues for the selected features and used separate feature branches to develop them. I completed and merged these pull requests:

- PR #4: Implement recipe favorites.
- PR #5: Implement 7-day meal planning.
- PR #6: Add grocery list generation, Docker, and CI.

I used meaningful commit messages to document changes. I also updated the main branch after merging my feature pull requests.

This process helped me understand how branches, commits, issues, and pull requests work together in a development project.

### 5. Testing

I used pytest to test the application's utility functions and verify that the features work correctly.

The final test suite contains **23 automated tests, and all 23 passed**.

For grocery list generation, I added tests for combining duplicate ingredients, keeping different units separate, handling empty meal plans, skipping unplanned days, handling unknown recipes, and rejecting invalid quantities.

I also manually tested the application through its command-line menu. I verified that grocery lists could be generated from the weekly meal plan.

### 6. Docker and Continuous Integration

I added a Dockerfile and `.dockerignore` to make the application easier to build and run in a container.

I successfully built the Docker image and ran the application inside a Docker container.

I also created a GitHub Actions workflow that automatically runs pytest when code is pushed to the main branch or when a pull request targets main.

For pull request #6, both automated checks passed:
- Python Tests
- GitGuardian Security Checks

This helped verify that the project passed its tests and did not contain detected secrets.

### 7. Challenges and Development Decisions

One important development decision involved how grocery list ingredients should be combined. I decided to combine ingredients only when both the ingredient name and unit match. For example, two entries for chicken measured in pounds can be combined, but an entry measured in pounds should remain separate from one measured in ounces. I chose this approach because the project does not include a unit-conversion system, and combining different units without conversion could produce incorrect quantities.

I also encountered a Docker setup issue when the Docker Engine was not running. The initial Docker build could not connect to the Docker daemon. After starting Docker Desktop, I verified that Docker was running and successfully built and launched the application.

Another lesson was the importance of testing unusual inputs, not just normal use cases. The additional grocery-list tests helped verify how the application handles empty plans, missing recipes, and invalid quantities.

### 8. AI-Assisted Development

I used AI assistance during development to help review and improve code, implement grocery list generation, add automated tests, and configure Docker and GitHub Actions.

I did not rely only on the suggested code. I checked the changes by running the application, executing the pytest suite, building the Docker image, and running the application inside the container.

The final results included 23 passing tests and successful GitHub Actions checks. This helped me understand that AI suggestions still need to be reviewed and tested before being included in a project.

### 9. Future Improvements

Although the three selected features are complete, the application could still be improved. Possible future improvements include adding more recipes, improving input validation, supporting ingredient unit conversions, and developing a graphical user interface.

### 10. Conclusion

This project helped me improve my Python programming, debugging, testing, and GitHub workflow skills. I successfully implemented all three selected features: Recipe Favorites, 7-Day Meal Planning, and Grocery List Generation.

I also gained experience using pytest, Docker, GitHub Actions, feature branches, and pull requests. Overall, this project gave me practical experience developing, testing, and organizing a software application.