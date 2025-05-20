# Installing MinVid using Docker
_Please note that I am completely green to Docker; this works for me, but if you find any bugs; please open an issue for it!_

**Pre-requisites**
- Docker

**Optional**
- Reverse-proxy setup for
- - Front-end -> port 8000
- - Back-end -> port 5000

I am no expert in reverse proxies and how to set those up, but I will update the guide with that info; once I learn it.

**Installation**
1) Clone the repository to your server / local machine
2) in the docker-compose.yml file; change the volumes directory to match whatever folder you want to map to be your data directory. I.E. If you're running on windows, this could be:

_volumes:_   
_- C:/DATA:/app/data_ 

or on Linux:

_volumes:_   
_- /home/user/DATA:/app/data_

3) In the MinVid-API folder, change your password in the `appsettings.json` file. 
4) open powershell and navigate (cd) to the repo root (where the docker-compose.yml file is)
5) type "docker-compose build", then wait for it to finish
6) type "docker-compose up" to start the solution (or start is using Docker Desktop if you wish)
7) Done
