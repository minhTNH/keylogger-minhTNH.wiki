**1. keylogger_normal.py**

First time you run this code, it will create its shortcut into "C:\Users\{username}\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup" . At the same time, the program will copy itself to "C:\Users\{username}\IamnotKeylogger\keylogger.exe" and hide this folder. It also creates keylog-year-month-day.txt here. The keylog is sent periodically to a specific email that you add in the code, and the keylog is removed.

**How to delete it:**

   1. Open task Manager, check background process and find "keylogger.exe", end this task.
   2. Remove the shortcut in "C:\Users\{username}\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup"
   3. Unhide the folder and remove the program as "C:\Users\{username}\IamnotKeylogger\keylogger.exe"
---------------------------------------------------------------
**2. keylogger_admin.py**

**Note**: If you are not aware of what you do with this code, please do not use it. This code can harm the system if you use improperly. I take no responsibility for what you done.

First time you run this code, it will insert a value to registry editor. Besides, it will copy itself to "C:\Users\{username}\IamnotKeylogger\keylogger.exe" and hide this folder. It also creates keylog-year-month-day.txt here. The keylog is sent periodically to a specific email that you add in the code, and the keylog is removed.

**How to delete it:**

   1. Open task Manager, check background process and find "keylogger.exe", end this task.
   2. Start -> Run -> type "regedit" -> Follow exactly this path: "Computer\HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run" . Find "IamnotKeylogger" value and delete it.
   3. Unhide the folder and remove the program as "C:\Users\{username}\IamnotKeylogger\keylogger.exe"

---------------------------------------------------------------
**3. keylogger_bypass_uac.py**

**Note**: If you are not aware of what you do with this code, please do not use it. This code can harm the system if you use improperly. I take no responsibility for what you done.

First time you run this code, it will insert two values to registry editor. Besides, it will copy itself to "C:\Users\{username}\IamnotKeylogger\keylogger.exe" and hide this folder. It also creates keylog-year-month-day.txt here. The keylog is sent periodically to a specific email that you add in the code, and the keylog is removed.

**How to delete it:**

   1. Open task Manager, check background process and find "keylogger.exe", end this task.
   2. Start -> Run -> type "regedit" -> Follow exactly this path: 
"Computer\HKEY_CURRENT_USER\Software\Classes\ms-settings\shell\open\command" . Find "DelegateExecute" key and delete it.
"Computer\HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run" . Find "IamnotKeylogger" value and delete it.
   3. Unhide the folder and remove the program as "C:\Users\{username}\IamnotKeylogger\keylogger.exe"

Thank you,
Minh Nguyen