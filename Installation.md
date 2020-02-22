# Get started with CAMA Project

## Windows - simple installation

### Install developer sofware

- Download the **git** client from https://git-scm.com/download/win and install it

- Download **NodeJS** from https://nodejs.org/en/download/ and install it

- Download **VSCode** from https://code.visualstudio.com/ and install it

### Clone the repository

- Open Visual Studio Code

- Got to the Terminal View:

![VSCode Terminal](https://raw.githubusercontent.com/healthhackersER/CAMA-CORE-Example/develop/docs/images/installation_vscode_terminal.PNG)

- Open a new console by clicking on `+`

- Use `cd` command to go to the directory you want the code to stay in, e.g. `cd C:/git`

- Run `git clone --branch develop https://github.com/healthhackersER/CAMA-CORE-Example.git`

### Open the repo and install dependencies

- In VSCode go to "File" > "Open Folder" > Select the `CAMA-CORE-Example` folder from e.g. `C:/git/CAMA-CORE-Example`

- Open a new Terminal window

![VSCode Terminal](https://raw.githubusercontent.com/healthhackersER/CAMA-CORE-Example/develop/docs/images/installation_vscode_terminal.PNG)

- Run `npm install` inside the terminal - takes a while (~20 min)

### Run the app for the first time

- Run `npm run web` inside the terminal 



## Docker version - simple installation

- 1) `cd docker`

- 2) `docker build healthhacker . `

## run Docker container

- 1) `docker run -p 19001:19001 -p 19002:19002 -p 19003:19003 -p 19004:19004 -p 19005:19005 -p 19006:19006 -v /docker_dir/project/CAMA-CORE-Example/docker:/CAMA/ -ti --name healthhacker healthhacker /bin/bash npm run web
`