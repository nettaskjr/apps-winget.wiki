Welcome to the apps-winget wiki!

instalation

Invoke-WebRequest -Uri "https://raw.githubusercontent.com/nettaskjr/apps-winget/main/install.bat" -OutFile "install.bat"; Start-Process -FilePath ".\install.bat" -Verb RunAs




Invoke-WebRequest -Uri "https://raw.githubusercontent.com/nettaskjr/apps-winget/main/install.bat" -OutFile "install.bat"

Invoke-WebRequest -Uri "https://raw.githubusercontent.com/nettaskjr/apps-winget/main/apps.csv" -OutFile "apps.csv"
