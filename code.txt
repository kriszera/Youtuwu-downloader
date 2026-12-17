@echo off
setlocal

title Youtuwu 

where yt-dlp >nul 2>nul
if errorlevel 1 (
    echo Instalando ytp-dl por favor espere :3  ...
    winget install yt-dlp
)

set /p "URL=Escriba el enlace para iniciar la descarga: "
if "%URL%"=="" (
    echo Debes poner un enlace :3 .
    pause
    exit /b 1
)

echo.
echo Descargando tu video espere lol ...
yt-dlp -f "bv*+ba/b" --merge-output-format mp4 -o "%%(title)s [%%(id)s].%%(ext)s" "%URL%"

echo.
if errorlevel 1 (
    echo Halgo no ha salido bien D:.
) else (
    echo Descarga completada :D.
)
pause
