Because these can't be fully automated, at least here's a list of all common Command Prompts/or PowerShell scripts:

1. Opening Command Prompt's file location
Start-Process explorer.exe "C:\Users\[Insert PC userID]\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\System Tools"

2. Running PowerShell as Admin(within Command Prompt)
powershell Start-Process powershell -verb RunAs