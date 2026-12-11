TITAN SYSTEM — Android APK project
==================================

Содержимое:
- www/index.html — приложение (HTML/CSS/JavaScript)
- www/assets/warrior-wallpaper.jpg — встроенные обои Warrior
- capacitor.config.json — настройки Capacitor
- package.json — зависимости проекта

СБОРКА APK (Windows / macOS / Linux)
------------------------------------
1. Установи Node.js LTS: https://nodejs.org/
2. Установи Android Studio и Android SDK:
   https://developer.android.com/studio
3. Распакуй архив.
4. Открой терминал в папке titan_system_apk и выполни:

   npm install
   npx cap add android
   npx cap sync android
   npx cap open android

5. В Android Studio дождись синхронизации Gradle.
6. Для тестовой установки: Build > Build Bundle(s) / APK(s) > Build APK(s).
7. APK будет в android/app/build/outputs/apk/debug/app-debug.apk

Для релизной публикации создай подписанный APK/AAB через:
Build > Generate Signed Bundle / APK.

Важно:
- Для каждой новой правки www/index.html выполни npx cap sync android.
- Данные тренировок и настройки сохраняются локально на устройстве.
- Очистка данных приложения может стереть прогресс.
- Приложение не требует аккаунта или интернет-подключения для основных функций.

Примечание по тренировкам:
План является редактируемым шаблоном. В 15 лет любые упражнения с сопротивлением
для шеи нужно предварительно согласовать с тренером/спортивным врачом и выполнять
без боли, без тяжёлого отягощения и без борцовских мостов.
