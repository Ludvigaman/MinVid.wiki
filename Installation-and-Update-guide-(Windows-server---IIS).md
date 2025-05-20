# Installing MinVid

**Pre-requisites**
- IIS
- .NET 9 Hosting Bundle

**Optional**
- Firewall opened for port 80, 8080, 443, 4443
- Ports forwarded for the same

**Creating the IIS applications**
1) Create two new IIS sites: MinVid and MinVid-API
2) Assign your DNS names, certificates etc if needed
3) Drag the contents of the "MinVid" folder into the "MinVid" site folder / root
4) Drag the contents of the "MinVid-API" folder into the "MinVid-API" site folder / root
5) In the MinVid folder -> Assets -> "config.json": change the "API_URL" to your API url
6) In the MinVid-API folder -> "appsettings.json": change the "AllowedOrigin" to your MinVid / frontend url, set a password too! 
7) Done, Start the sites in IIS!

# Updating MinVid
Start by downloading the release ZIP files. 
- MinVid.ZIP (Front end)
- MinVid-API.ZIP (Back end)

**Front-end**
1) Backup your config file (/assets/config.json)
2) Delete all the contents from your current front-end installation folder
3) Copy all contents from the new MinVid.ZIP file into your installation folder
4) Put your backed up config file into the /assets folder
5) Done

**Back-end**
1) Backup your config files (/web.config AND /appsettings.json)
2) Stop the IIS application pool for your API site
3) Delete all the content from the installation folder
4) Copy all contents from the new MinVid.ZIP file into your installation folder
5) Put your backed up config files back into the installation folder
6) Start the application pool again
7) Done