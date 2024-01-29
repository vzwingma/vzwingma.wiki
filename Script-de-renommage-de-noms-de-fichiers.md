# Script de renommage des noms de fichiers avec des leadings 0

Script pour renommer le nom des fichiers sur 4 caractères : 
* 1.jpg, 2.jpg, etc. ==>  0001.jpg, 0002.jpg

ce qui donne : 


```cmd

@echo off
setlocal ENABLEDELAYEDEXPANSION

for %%f in ("ori\*.*") do (
    set filename=%%~nf
    set /A "numericName=1!filename!"
    set "formattedName=000!numericName!"
    set "finalName=!formattedName:~-4!%%~xf"
    ren "%%f" "!finalName!"	

	
)

echo Done renaming files.

endlocal

```