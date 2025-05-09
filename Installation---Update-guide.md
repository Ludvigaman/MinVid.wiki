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
6) In the MinVid-API folder -> "appsettings.json": change the "AllowedOrigin" to your MinVid / frontend url.
7) Done, Start the sites in IIS!