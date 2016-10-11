## Prerequisites

* Docker & Docker-Compose
  * Installation for [Windows](https://github.com/twittwer/meanDocker/wiki/Setup#docker-installation-for-windows)
* Node & NPM

## Project Setup

1. Clone the repository
  * `git clone https://github.com/twittwer/meanDocker.git`
  * `cd meanDocker`

2. Install Dependencies
  * `cd ./backend && npm install`
  * `cd ../frontend && npm install`

3. Start Containers
  * `docker-compose up`

***

### Docker Installation for Windows

1. Install Docker Toolbox

2. Start Docker Quickstart Terminal (remember the DockerVM IP)

3. Edit `C:\Users\{{username}}\.bashrc`
  * `eval $(docker-machine env default --shell bash)`

4. Edit `C:\Windows\System32\drivers\etc\hosts`
  * `{{DockerVM IP}} local`
  * `{{DockerVM IP}} api.local`

5. Start [Project Setup](https://github.com/twittwer/meanDocker/wiki/Setup#project-setup)

> Projects Docker Files had to be in the User directory