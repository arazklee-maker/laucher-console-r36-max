# Console Launcher (Android 4.4, API 19)

## Сборка APK через GitHub Actions
1. Создайте новый репозиторий на github.com.
2. Загрузите в него все файлы этого проекта (включая папку `.github`).
3. Откройте вкладку **Actions** → сборка **Build APK** запустится сама
   (или нажмите **Run workflow**).
4. Когда сборка станет зелёной, откройте её и скачайте артефакт
   **ConsoleLauncher-debug** (внутри `app-debug.apk`).
5. Установка: `adb install app-debug.apk`, затем нажмите Home и выберите лаунчер.
