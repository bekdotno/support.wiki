# Changing password

## Step 1: Log in using terminal

**Mac:** Open the Terminal application. You will find this in /Applications/Utilities, (/Programmer/Verktøy if you use Norwegian).

**Linux:** Linux users use the terminal.

**Windows:** Windows-users must first download a ssh client, for instance [this one](http://www.colorado.edu/its/security/SSHSecureShellClient.exe).

## Step 2: Change the password

Once the terminal is open, write the following:

`ssh <your_username>@thor.bek.no`

If you are asked wether you want to continue or connect, type in `y` for yes and hit return.

Now you can run a command named `passwd` to change your password. First type the following into the terminal:

`passwd`

You will be asked to provide your current password. Next you will be asked to type in your new password, and to retype it. Just follow the directions. If everything works as expected, you will end up with the following confirmation message in the terminal:

`passwd: all authentication tokens updated successfully`

Now write

`exit`

and hit return, and you are done. Please remember to update your password in your mail client. 


<iframe src="https://player.vimeo.com/video/139142768?title=0&byline=0&portrait=0" width="425" height="239" frameborder="0" webkitallowfullscreen mozallowfullscreen allowfullscreen></iframe>