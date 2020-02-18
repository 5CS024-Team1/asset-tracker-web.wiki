## Programs/Apps for Development

* [Visual Studio Code](https://code.visualstudio.com/)
* Optional: [GitKraken](https://www.gitkraken.com/)
* [Node JS](https://nodejs.org/en/)
* Backend: [PHP](https://www.php.net/)
* Database: [XAMPP](https://www.apachefriends.org/index.html)

Install all programs above first. Then follow these steps

- Clone the repo using GitKraken or download the .zip from the code page and extract it somewhere. 
- Open the folder in Visual Studio Code. 
- Open a terminal and run `npm install` to install any missing components for development.
- Run `npm start` to start the ReactJS portion of the web app.
- Navigate to `localhost:3000` to view the web app

### Enabling the Backend API

- Open a new terminal inside Visual Studio Code 
- Type and run `start_php.bat` to enable the `/api/` portion

### Enabling Database Usage

- Download and install XAMPP
- Open "Xampp-control.exe"
- Click 'Config'  button for 'Apache' and edit the "PHP (php.ini)" file
- Remove the `;` from the start of the lines to match the image below and then save and close the text file
- Click 'Start' buttons on MySQL and Apache.
    - Note: You only need to start Apache if you wish to edit the SQL database
- Go to `localhost:8080/phpmyadmin/` to edit the MySQL databases

![](https://i.imgur.com/721lXxq.png)
