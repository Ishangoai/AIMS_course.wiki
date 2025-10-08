## Download Required Desktop software
1. VS Code - https://code.visualstudio.com/download
2. Docker desktop - https://docs.docker.com/desktop 

Be sure to Launch the applications after installation

3. Dev containers - https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers

# Launch your local Dev container
1. Launch the vs-code Command Palette with `cmd+shift+p` (or `ctrl+shift+p` on windows), enter the command below and press `Enter`
```
>Dev Containers: Clone Repository in Conatiner Volume...
```
2. To Clone the aims-course repository, paste this link and press Enter `https://github.com/Ishangoai/AIMS_course.git`

3. Copy the contents of [this env file](https://drive.google.com/drive/folders/1Cl8Cdw6-O_hJr38Ky3iWiYA564nUWKcB?usp=sharing) into a `.env` file in your project root and update the necessary variables, such as `GITHUB_USER` with your GitHub username.

4. Run this command just once to enable your dev container read your .env always
```bash
$ echo 'export $(grep -v "^#" .env | xargs)' >> ~/.bashrc && source ~/.bashrc
```

That is it!!! 



