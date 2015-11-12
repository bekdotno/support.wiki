The BEK server supports file services using SMP, AFP and SFTP.

## Logging in

### AFP - Apple Filing Protocol

* AFP only works on Mac computers, but if you use Mac, this is a very user friendly way of accessing the server. In Finder, select `Go > Connect to Server` from the menu bar.
* Connect to `afp://username@thor.bek.no`
* Provide your password
* Now you get a list of the shares that you have access to. Pick the one you want. The share comes up as an ordinary Finder window.

### SMP - From Mac

* This is very similar to the above. In Finder, select `Go > Connect to Server` from the menu bar.
* Connect to `smb://username@thor.bek.no`
* Provide your password
* Now you get a list of the shares that you have access to. Pick the one you want. The share comes up as an ordinary Finder window.


### SFTP - Secure (SSH) File Transfer Protocol

Connect to `sftp://thor.bek.no` and provide your username and password.
You will arrive in your home folder on the server. If you need to access other shared folders that you do have access to, you will have to navigate up in the folder structure and from there to the appropriate folder.

### FTP - File Transfer Protocol

For security reasons FTP is disabled at Thor.

## Where do you find your stuff?

The main disk at Thor has limited capacity, and each user has limited disk space available at this disk. When you log in you'll see some additional shares: `Groups_ThorData`and `Users_ThorData`. 

* If you want to access folders that are only yours, look for your folder inside `Users_ThorData`.
* If you want to access a folder that is shared with others (e.g. a band, ensemble, organisation or a project), look for a folder in the `Groups_ThorData` folder.

If you are looking for a folder containing website content, you will find it in the "Sites" subfolder.