This entry explains, through a use case, how to use the WSN-DD tool. If you haven't yet installed it, you need to click [here](https://github.com/david7189/wsn-dd/wiki/Installation/) and follow all its steps. To go back to the Home of the Wiki, click [here](https://github.com/david7189/wsn-dd/wiki/).

You need to start the Apache and MySQL services. This is achieved by typing the following as the root user:

```console
# /opt/lampp/manager-linux.run
```

That should open a GUI that helps you manage the XAMPP services. On this window, go to the second tab called "Manage Servers" and click **Start** on the _MySQL Database_ and _Apache Web Server_. After a couple of seconds, a light should tilt green on the left of both of these services and the Status column should display "Running":

![Services](https://github.com/david7189/wsn-dd/blob/master/images/Wiki/services.png)

Next, go to your browser and type "localhost/wsn-dd". That should send you to the index page of the project, which should look like this:

![Project](https://github.com/david7189/wsn-dd/blob/master/images/Wiki/project.png)

Click on the big red button. It will redirect you to a Google page where you will be able to login using your regular google account (if you weren't already logged in on the same browser).

![Login](https://github.com/david7189/wsn-dd/blob/master/images/Wiki/login.png)

Once logged it, the page will redirect you to the starting point of the deployment management menu:

![Home](https://github.com/david7189/wsn-dd/blob/master/images/Wiki/home.png)

Notice, on the left, you have a small block where you'll be able to log out from the tool whenever you want. On that same block, you should see, as well, a picture and profile name of the Google account you used to log in. On the upper-right corner there is a language menu that currently supports english and spanish. Below it you'll find another block that lets you move back and forth between the different steps of the deployment definition, save the current state of your deployment and load back the main menu. Notice this block is currently unavailable since you have not yet created (or loaded) any deployment. The main block in the middle allows you to create, load and manage (share, unshare, modify, delete and copy) your deployment. We'll walk you through all of these steps eventually, but for now, let's start by creating a new deployment.