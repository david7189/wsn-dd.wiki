This entry explains how to install the WSN-DD tool on a Linux machine. To go back to Home, click [here](https://github.com/david7189/wsn-dd/wiki).

First things first: You need a Linux machine. You can work on a virtual machine if you want. We recommend a Debian-based distro like Ubuntu or Linux Mint, but any distro should work.

Once you have your environment all set up, you need to have SNEE properly installed on your machine. Steps for doing so are available (or should be soon) [here](https://github.com/SNEEManchester/SNEEManchester.github.io/wiki).

You need to have Apache, PHP and MySQL installed. For this purpose, we have chosen to install XAMPP due to its ease of installation and management. Download XAMPP from [this site](https://www.apachefriends.org/index.html) and learn how to install it from [this site](https://www.apachefriends.org/faq_linux.html)

Download the code from this Github page ([here](https://github.com/david7189/wsn-dd/)) and place it in a new folder called _wsn_dd_ that you need to create inside the _htdocs_ folder of your xampp environment (on DEB distros, this is _/opt/lampp/htdocs_).

Create a global variable called **WSN_DD** that points to the _wsn_dd_ folder you created in the previous step. This can be achieved in a number of ways. The easiest is to edit the _.bashrc_ file that resides inside the root folder of the user account you will be working in and put a new line at the end declaring the new variable. _Notice that, depending on your Linux distribution, the file may have a different name_. The detailed instructions for doing so are:
```console
$ cd ~
$ echo "export WSN_DD=/opt/lampp/htdocs/wsn_dd" >> .bashrc
$ source .bashrc
```

Now you need to create and configure the database for the project. First, you need to start the Apache and MySQL services. This is achieved by typing the following as the root user:

```console
# /opt/lampp/manager-linux.run
```

That should open a GUI that helps you manage the XAMPP services. On this window, go to the second tab called "Manage Servers" and click **Start** on the _MySQL Database_ and _Apache Web Server_. After a couple of seconds, a light should tilt green on the left of both of these services and the Status column should display "Running":

![Services](https://github.com/david7189/wsn-dd/blob/master/images/Wiki/services.png)

Now, go to your default browser and type "localhost/phpmyadmin" on the URL. You should be redirected to the MySQL management site. Click on the first tab that says "Databases" and on the _Create database_ form, type "wsn-dd" and click on "Create":

![DB](https://github.com/david7189/wsn-dd/blob/master/images/Wiki/db.png)

You have just created the database that will be used to store the data of your future deployments. However, it still lacks the structure. In the root of the _wsn_dd_ folder, you will find a file called **SQL_TABLES_2.sql**. Open it using whatever editor you prefer and copy all of its contents. Now, go back to the _phpmyadmin_ page you opened earlier where you should now be able to see the _wsn-dd_ database on the menu to the left. Click on it to open the database. You should see a minus sign to the left of it and a list of the tables it contains (none, for now):

![DB2](https://github.com/david7189/wsn-dd/blob/master/images/Wiki/db2.png)

Now click on the second tab called _SQL_, paste all of the contents you copied from the _SQL_TABLES_2.sql_ file and click on the **Go** button:

![DB3](https://github.com/david7189/wsn-dd/blob/master/images/Wiki/db3.png)

You should see a green message saying that the SQL queries were executed correctly.

Next up is the Google API that the project will use to log in users using their Google accounts. Essentially, you need a _Client ID_ and a _Client Secret_ which are provided by Google. We will give you some general instructions for obtaining them, but you should head over to the official documentation from [this site](https://developers.google.com/api-client-library/php/auth/api-keys) in case you run into any trouble. Naturally, you need to have a Google account to continue.

Go to [https://console.developers.google.com/project](https://console.developers.google.com/project) and click on "Create Project". On the menu to the left, click on **APIs & auth** and then on **Credentials**. Click on **Create new key** and on the pop-up menu, click on **Server key**. You should be able to see some codes that just appeared on the screen. You'll be needing the Client ID and the Client Secret later on, so please write them down on a separate file.

Once again, go to the _wsn_dd_ folder and, inside it, go to the _auth_ folder. Open both the **db_config.php** and the **google_config.php** files. On the first file, you need to enter your username and password for the database on lines 3 and 4 respectively. If you have not made any additional changes to the database, your username should be "root" and your password should be blank (""). On the second file, you need to enter the Google Client ID and Google Client Secret you should already have, on lines 3 and 4.

Go to the XAMPP management GUI you opened earlier (if you closed it, you can reopen it by following the very same steps you used to open it) and hit "Restart" on both the services (or simply "Start" if you had previously shut them down).

If everything's been done correctly so far, it's finally time to test the tool on your browser. Go to _localhost/wsn_dd_ and if you see the following screen, congratulations and welcome to the Wireless Sensor Network Deployment Design tool:

![Project](https://github.com/david7189/wsn-dd/blob/master/images/Wiki/project.png)

## Optional: Running the project as a web server

The xampp you installed is configured by default to run display webpages that are requested only inside localhost. If you will only be accessing the project locally, you don't need to follow this step. However, you need to configure it to allow it to be accessed from remote locations (like an actual web server).

Do the following from a terminal as root user:

```console
# cd /opt/lampp/etc/extra
# nano httpd-xampp.conf
```

That'll let you open the file _httpd-xampp.conf_ for editing. Go to the end of the file and put a hash sign at the beginning of all the lines after the one that says: **New XAMPP security concept**. That should end up with a file looking like this at the end:

![Security](https://github.com/david7189/wsn-dd/blob/master/images/Wiki/security.png)

Type Ctrl+X to close and when prompted if you want to save the changes, hit "y" and enter. After this step, you need to restart the services once again.

You're done with the installation process. To go back to the home of the Wiki, click [here](https://github.com/david7189/wsn-dd/wiki). To go to the User Guide and actually learn to use the tool, click [here](https://github.com/david7189/wsn-dd/wiki/User-Guide).