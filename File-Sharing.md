The BEK server supports file services using SMP, AFP and SFTP.

## AFP - Apple Filing Protocol

AFP only works on Mac computers, but if you use Mac, this is a very user friendly way of accessing the server. In Finder, select `Go > Connect` to Server from the menu bar.
Connect to afp://username@thor.bek.no
Provide your password
Now you get a list of the shares that you have access to. Pick the one you want. The share comes up as an ordinary Finder window.

## SMP - From Mac

This is very similar to the above. In Finder, select `Go > Connect` to Server from the menu bar.
Connect to smb://username@thor.bek.no
Provide your password
Now you get a list of the shares that you have access to. Pick the one you want. The share comes up as an ordinary Finder window.


## SFTP - Secure (SSH) File Transfer Protocol

Connect to sftp://thor.bek.no and provide your username and password.
You will arrive in your home folder on the server. If you need to access other shared folders that you do have access to, you will have to navigate up in the folder structure and from there to the appropriate folder.
Here are suggestions of SFTP clients:
Mac – try FUGU
Windows - prøv WinSCP

## FTP - File Transfer Protocol

For security reasons FTP is disabled at Thor.