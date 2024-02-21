# Project Setup
The page gives instructions on how to setup the 2 different environments. One for development and one for production.  

# Table of Contents
>* [Development](#development)
>   * [MySQL Setup](#mysql-setup)
>   * [Dev .env](#dev-env)
>   * [Commands](#commands)
>* [Production](#production)
>   * [MySQL](#mysql)
>   * [Prod .env](#prod-env)
>   * [Ngnix](#ngix)
>   * [PM2](#PM2)
>   * [Commands](#commands)
>* [Mobile](#mobile)
>   * [iOS](#ios)
>   * [Android](#android)


## Development

### MySql Setup

In order for this project to work there must be a MySQL database built with values and running.
* Run the `mirror.sql` file in MySQL workbench and it will build the entire database.
* Rebuild the database
  * Drop the schema in MySQL workbench
  * Rerun the `mirror.sql` file
* Run the `testvalues.sql` file to quickly populate the database

### Dev env
The .env needs to be put in `/drury_mirror_portal` directory. The file needs to contain these elements below with the correct values.

Replace the values of these in .env file
* SENDGRID_API_KEY
* JWT_SECRET
* MYSQL_HOST
* MYSQL_USER
* MYSQL_PASS
* MYSQL_DB
* MYSQL_PORT 

Access the following google docs to see SENGRID_API_KEY and JWT_SECRET values:

https://docs.google.com/document/d/1_03VPJplpfEtwF2HnyLsmDc9keWnRRn1STmURelP3s0/edit

<pre><code>NEXTAUTH_URL=http://localhost:3000/
NEXT_PUBLIC_API_PATH= keep empty
SENDGRID_API_KEY= sendgrid api key
JWT_SECRET= the secret key
MYSQL_HOST= your mysql IP
MYSQL_USER= your mysql workbench username
MYSQL_PASS=your mysql workbench password
MYSQL_DB= your mysql database name
MYSQL_PORT= your mysql port
MY_ENVIRONMENT=development </pre></code> 

### Commands

Run these commands to start the development build.
* `npm install --force` (Make sure you are in the drury_mirror_portal folder)
* `npm run dev`

Additional installs if errors occur: 
* `npm install multer --force` (for image uploading)

## Production

### Commands

Run this command to start the production build.
* `npm install --force` (Make sure you are in the drury_mirror_portal folder)
* `npm run build`

### Ngnix
This is the configuration for Ngnix  
<pre><code>location /mirror/ {  
    proxy_pass http://localhost:3230/;  
    proxy_set_header Upgrade $http_upgrade;  
    proxy_set_header Connection 'upgrade';  
    proxy_set_header Host $host; 
    proxy_set_header X-Real-IP $remote_addr;  
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;  
    proxy_set_header X-Forwarded-Proto $scheme;  
}</pre></code>

### PM2

* `pm2 start npm --name my-project -- run start`
* `pm2 status` will show the current projects, make note of the ID's
* `pm2 stop <ID>` will stop that particular project

### MySQL

* Navigate to the SQL folder in the project or where the mySQL scripts are.
* Login into MySQL server
   * `mysql -u du_mirror -p
   * Enter the password
* `CREATE DATABASE du_mirror;`
* `USE du_mirror;`
* `SOURCE mirror.sql;` Builds the database and all the tables needed
* `SOURCE testvalues.sql` or `SOURCE presentation.sql` or `SOURCE <your own script>`


### Prod .env

Replace the values of these in .env file
* SENDGRID_API_KEY
* JWT_SECRET
* MYSQL_HOST
* MYSQL_USER
* MYSQL_PASS
* MYSQL_DB
* MYSQL_PORT 

<pre><code>NEXTAUTH_URL=http://mcs.drury.edu/mirror
NEXT_PUBLIC_API_PATH=mirror
SENDGRID_API_KEY= sendgrid api key
JWT_SECRET= the secret key
MYSQL_HOST= server mysql IP
MYSQL_USER= server mysql username
MYSQL_PASS= server mysql password
MYSQL_DB= server mysql name
MYSQL_PORT= server mysql port
MY_ENVIRONMENT=production </pre></code>

## Mobile

### iOS
To start you must be in the `main-frontend` branch.

* Make sure Xcode is installed and completely updated.
* Run `ipconfig getifaddr en0` to get your IP address.
* Copy and paste the IP address and paste it into the `capacitor.config.json` - `url: "https://<Your IP>:3000"`
* Start the next node server (Development Steps Above).
* Run the command `npx cap -h`. This command brings up the help menu and it useful to follow.
* Run the command `npx cap copy`.
* Run the command `npx cap sync`.
* Run the command `npx cap run ios` (Home Brew & Cocoapods need to be installed)
* Xcode and the simulator will launch, just wait for the files to be indexed. 
* Make sure a device is selected, then select the play button.

Setup MySQL locally: 
* run command `brew services start mysql`
* use the following settings and test the connection 
    - if the connection is unsuccessful, run `brew services list` to make sure mysql is running 
    - and run  `ps aux | grep mysql` to check the active connections
￼
<img width="897" alt="Screenshot 2024-02-10 at 11 07 13 PM" src="https://github.com/Developer-DUCS/MirrorApp-2324/assets/76448966/7afd580d-8ac2-49b5-9ba7-002e651e9f7d">

* then run the mirror.sql query and the testvalues.sql query on the local connection on workbench (located in `main-backend` branch)
* on a third terminal (right click on backend -> "open in integrated terminal"):
- run `node mysqldb.js`


Launch on physical iPhone
* #### Make sure the phone is on the same network and subnet as the computer you are using.
* Make sure phone is in developer mode
* Plug phone into computer
* Select the correct device 
* Select Run 

### Android
The first step in the android project setup is making sure you install a compatible emulator from the android studio device manager. If you already have a API level 33 android emulator, you may skip this step.

* Install [Android Studio](https://developer.android.com/studio)
* Open Android Studio
* Open Device Manager
![device-manager](https://raw.githubusercontent.com/Developer-DUCS/TheDruryMirrorApp/documentation/devicemanager.png)
* Click "Create Device"
 * For this example we're using `Pixel 4`, but you should use `Pixel 4 API 33`
![device-manager-phone](https://raw.githubusercontent.com/Developer-DUCS/TheDruryMirrorApp/documentation/devicemanager-2.png)
* Click "Next"
* You should see a list of APIs to install. Click Tiramisu's download button, Tiramisu has an API level of 33 which is what we used for this project.
![API](https://raw.githubusercontent.com/Developer-DUCS/TheDruryMirrorApp/documentation/download-dm.png)
* Click "Done" once the API is finished installing
* Click "Next"
* Leave the default settings
* Click Finish

Second, set up the project on VSCode or a similar editor.

* [Install VSCode](https://code.visualstudio.com/download)
* Create a folder where you can access this project
* Open VScode, open the folder you just created for the project
* Click `Terminal` then `New Terminal`
* Do `gh repo clone Developer-DUCS/TheDruryMirrorApp`
* Switch to the Mobile-App-Prod branch

You should now have all the project requirements for the project.
Third, set up the capacitor requirements

* In VSCode, run the following commands in your terminal:
   * Run `npm install --force` to install all the node modules
   * Run `npm run dev` to start the node server
   * Run `npx cap sync` to sync files with the capacitor module
   * Run `npx cap add android` to add the capacitor android app
   * Run `npx cap open android` to open Android Studio
* On Android studio, do a `cold boot` on your Pixel 4 API 33 by going to `device manager`, click the three dots next to your install emulator, then click `cold boot now`
![Cold Boot](https://raw.githubusercontent.com/Developer-DUCS/TheDruryMirrorApp/documentation/coldboot.png)
* The emulator might take a while to load for the first time. Wait for it to load, you can tell when it's done once you see the home screen and wallpaper.

![Emulator](https://raw.githubusercontent.com/Developer-DUCS/TheDruryMirrorApp/documentation/emulator.png)
* Go back to your VSCode editor, inside your terminal, run `npm run dev` to start the node server. The node server is required to run the app.
* Open a new terminal in VSCode, run `npx cap run android` to open the application on your android emulator. Select the emulator you installed, in this case it should be `Pixel_4_API_33`. This setup may take a while, a white screen will appear for a few seconds.
* You should be presented with the mobile app if everything is done correctly.

## Troubleshooting
* if the android screen is white or has any sort of connection error (i.e. "ERR_CONNECTION_TIMED_OUT" or "ERR_CONNECTION_REFUSED")
1. edit the `capacitor.config.json` file
2. change the "server", "url" to "http://*your machine's IPv4*:3000
3. save file and re-run

Finding ip addresses:
* Windows: type `cmd` into terminal then `ipconfig`
* Linux: type `hostname -I` into terminal