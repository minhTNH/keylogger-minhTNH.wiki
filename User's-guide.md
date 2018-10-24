Welcome to the keylogger-minhTNH wiki!


**Some variables in the source you should notice:**

TO_EMAIL = 'youremail@gmail.com' #Change to your email

PS_EMAIL = 'yourpassword'        #Change to your password

PERIOD = 1800.0 #seconds         #The period between sending emails

TARGET_NAME = 'target 1'         #Name of a target

SVR_MAIL = 'smtp.gmail.com:587'  #Server mail. Here I use gmail


**Troubleshooting:**

- SMTPAuthenticationError when sending mail using gmail:

Sign in the gmail account that you use in the program, click the link below, and press the Turn On toggle button:
https://www.google.com/settings/security/lesssecureapps

- Windows Defender may block this program, I will research this problem someday. Now you have to open Windows Defender and allow it.

**Creating the stand-alone executable:**

Run these command at the folder you store the source files
   >pip install pyinstaller

   >pyinstaller -w -F keylogger.py

-w: remove the opening of command prompt

-F: the executable is a single file

Now grab the exec file in the **dist** folder and enjoy it!

Thanks,
Minh Nguyen