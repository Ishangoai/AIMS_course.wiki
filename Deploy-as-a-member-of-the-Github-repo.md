1. Add your github username to this sheet - https://docs.google.com/spreadsheets/d/1UUDgB_7yZ8pkJs3lWnTBH4bVJNuNGQYCoSuiudQ62Oo/edit?usp=sharing. Your teaching assistants will add you as contributors to the repo.

2. Open in Codespaces\
Press the `,` key on the repository's GitHub page to open it in a new Codespace. This will automatically set up your development environment.

3. Add Your Student Folder\
Once the Codespace has loaded, copy the example folder and rename it with your GitHub username. 🔔 Make sure the folder name matches your GitHub username exactly!


```bash
git checkout -b feature_branch_$GITHUB_USER
cp -rf src/students/example/ src/students/$GITHUB_USER
```

4. Commit and Push Your Changes\ 
Add the new folder to the staging area, commit your changes, and push directly to the development branch. Since you have push access, a separate branch isn't strictly necessary for this step, but it is good practice.


```bash
git add .
git commit -m "initial commit student folder"
git push origin $GITHUB_USER
```

5. Open a Pull Request\
Go to the GitHub page for Ishangoai/AIMS-course and create a New Pull Request. Ensure the base branch is development and the compare branch is your new student branch.