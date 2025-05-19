# Installing MinVid using Docker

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

_**volumes:**_
_**- C:/DATA:/app/data  **_ 

or on Linux:

_**volumes:**_
_**- /home/user/DATA:/app/data  **_
