# PCKeyboardRemote

Пульт-клавіатура для ПК: iPhone/iPad → Windows/macOS через Wi‑Fi.

## Що вже є

- підключення до сервера за IP-адресою та портом;
- захисний PIN;
- текстове поле для надсилання довільного тексту;
- QWERTY-клавіатура;
- Enter, Tab, Backspace, Shift, Ctrl, Alt, стрілки та Escape;
- сервер для Windows/macOS на Python.

## Важливо про Bluetooth

Звичайний iOS-застосунок не може напряму виступати Bluetooth HID-клавіатурою. Тому цей прототип використовує Wi‑Fi. Для Bluetooth потрібен окремий апаратний HID-модуль або спеціальний сертифікований стек.

## Найпростіший аварійний сценарій для Windows

Підготуйте це заздалегідь, поки клавіатура ще працює:

1. Скопіюйте папку `Windows` на робочий стіл ПК.
2. Створіть ярлик для `start_emergency_server.bat` у папці автозапуску Windows або просто залиште ярлик на робочому столі.
3. Один раз дозвольте програмі доступ у Windows Firewall для приватних мереж.
4. Переконайтеся, що ПК і телефон підключені до однієї Wi‑Fi мережі.

Коли клавіатура перестане працювати: відкрийте ярлик подвійним кліком миші, відкрийте застосунок на телефоні, введіть IP ПК і PIN `1234`, натисніть «Підключити». Після цього можна клацнути мишкою у браузер або поле Wi‑Fi-пароля, а текст набрати телефоном.

Цей Windows-варіант не потребує Python і сторонніх бібліотек. Для захисту змініть PIN у `.bat` та в застосунку.

## Запуск сервера вручну

У Windows PowerShell:

```powershell
cd PCServer
py -m pip install pynput
py server.py --pin 1234
```

Знайдіть IPv4-адресу ПК командою `ipconfig`, наприклад `192.168.1.25`, і введіть її в застосунку. Якщо Windows Firewall запитає дозвіл — дозвольте доступ у приватній мережі.

Для збереження доступу до інтернету ПК має залишатися підключеним до роутера через Wi‑Fi або Ethernet. Телефон може бути підключений до того самого роутера; мобільний інтернет телефону для локального підключення зазвичай не підходить.

## Вибір Windows або macOS

У застосунку є перемикач платформи Windows/macOS. Для Windows використовуйте папку `Windows` — там є запуск без Python. Для macOS використовуйте `MacServer/server.py`:

```bash
cd MacServer
python3 -m pip install pynput
python3 server.py --pin 1234
```

Першого разу macOS попросить надати Terminal або Python дозвіл **Accessibility** у `System Settings → Privacy & Security → Accessibility`.

## Збірка iOS-застосунку

Потрібен Mac з Xcode. Створіть у Xcode новий проєкт **iOS App** з назвою `PCKeyboardRemote`, SwiftUI, Swift, а потім замініть створені файли на файли з `iOS/PCKeyboardRemote/`. У Signing & Capabilities виберіть свій Apple Developer Team. Для IPA: `Product → Archive → Distribute App`.

## Встановлення через Sideloadly

Sideloadly не встановлює `.swift`-файли або ZIP-архів із вихідним кодом — потрібен готовий `.ipa`.

1. На Mac відкрийте проєкт у Xcode, виберіть iPhone як destination і виконайте `Product → Archive`.
2. У вікні Organizer натисніть `Distribute App` → `Development` або `Ad Hoc` і експортуйте `.ipa`.
3. На Windows/macOS встановіть Sideloadly з офіційного сайту, підключіть iPhone кабелем і натисніть `Trust`, якщо iPhone запитає.
4. Перетягніть `.ipa` у Sideloadly, виберіть пристрій, увійдіть у Apple ID та натисніть `Start`.
5. На iPhone відкрийте `Settings → General → VPN & Device Management` і довіртеся профілю Apple ID. Для iOS 16+ увімкніть `Settings → Privacy & Security → Developer Mode`.

Безкоштовний Apple ID зазвичай дозволяє підписувати sideload-застосунок приблизно на 7 днів; потім його потрібно встановити повторно. Для довшого терміну потрібен платний Apple Developer account або інший підписувальний сервіс.

## Як зібрати IPA з Windows без Mac

У корені комплекту вже є `project.yml` та `.github/workflows/build-ipa.yml`.

1. Створіть безкоштовний акаунт на GitHub і новий порожній репозиторій.
2. Завантажте в нього весь вміст цієї папки разом із прихованою папкою `.github`.
3. На GitHub відкрийте вкладку `Actions`, виберіть `Build unsigned IPA` і натисніть `Run workflow`.
4. Після завершення відкрийте виконання workflow і скачайте artifact `PCKeyboardRemote-unsigned-ipa`.
5. Розпакуйте artifact, відкрийте Sideloadly на Windows, перетягніть `.ipa`, підключіть iPhone та натисніть `Start`.

GitHub збирає застосунок на macOS у хмарі, а Sideloadly підписує його вашим Apple ID. Не публікуйте пароль Apple ID у GitHub; вводьте його лише у Sideloadly. Якщо GitHub не показує `Actions`, відкрийте `Settings → Actions → General` і дозвольте запуск workflows.

Для тестування на iPhone достатньо натиснути Run і дозволити застосунку доступ до локальної мережі. У проєкті має бути `NSLocalNetworkUsageDescription` зі значенням на кшталт: `Застосунок підключається до вашого ПК у локальній мережі.`
