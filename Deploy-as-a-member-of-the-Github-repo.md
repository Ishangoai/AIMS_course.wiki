1. Add your github First Name, Surname, github handle, and AIMS email address to [this](https://docs.google.com/spreadsheets/d/12SHWM6LkR46cz4I3X5enuOS6ct5yZptjX2oHy04kXUk/edit?usp=sharing) sheet. Your teaching assistants will add you as contributors to the repo.

2. Open in Codespaces\
Press the `,` key on the repository's GitHub page to open it in a new Codespace. This will automatically set up your development environment. Use the lowest compute specifications to save cost. 

3. Add Your Student Folder\
We follow the [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow) branching strategy in this course. Once the Codespace has loaded, create a new feature branch from the `development` branch. Then copy the example folder and rename it with your GitHub handle. 🔔 Make sure the folder name matches your GitHub handle exactly!

```bash
git checkout -b feature_branch_$GITHUB_USER
cp -rf src/students/example/ src/students/$GITHUB_USER
```

4. Commit and Push Your Changes\
Add the new folder to the staging area, commit your changes. Then push your branch with its changes to GitHub. When you push, feature_branch_$GITHUB_USER will be created on GitHub. 


```bash
git status
git add .
git commit -m "initial commit student folder"
git push origin feature_branch_$GITHUB_USER
```

5. Open a Pull Request\
Go to the GitHub page for Ishangoai/AIMS-course and create a New Pull Request. Ensure the base branch is development and the compare branch is your new feature branch.

6. The code checks will run to check if there are any style or syntax issues. 

7. If they pass, merge your PR. If they fail, co back to the code and fix the code errors.

8. After merging, delete your feature branch from GitHub.

9. Your application will deploy to GCP. Navigate to the URL: https://aims-course-service-{GITHUB_USER}-186773437176.europe-west2.run.app