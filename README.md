Sphere
Sphere — прототип минималистичного браузера для Windows на WebView2/Chromium с настраиваемой стартовой страницей, инструментами приватности и анимацией сферы.

Требования
Windows 10 или 11, x64
.NET 8 SDK для сборки проекта
Microsoft Edge WebView2 Evergreen Runtime для запуска
Node. js для проверки синтаксиса JavaScript
Сборка и запуск
Запустите Запустить.bat для публикации приложения и откройте его. Чтобы собрать приложение, не открывая его, запустите Собрать.bat.

Эквивалентная команда публикации:

dotnet publish src/LiniyaBrowser/LiniyaBrowser.csproj -c Release -r win-x64 --self-contained false -o publish-sphere
Сгенерированное приложение — publish-sphere/Sphere.exe.

__Тесты__
dotnet test SphereBrowser.sln -c Release
node tests/check-scripts.mjs
