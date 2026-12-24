<div align="center">

# Гармония (Harmony)

**Лёгкий и быстрый нативный аудиоплеер для macOS с поддержкой Lossless-форматов и 10 FFT-анализаторов спектра**

![macOS](https://img.shields.io/badge/macOS-13_Ventura%2B-334155?style=flat-square&logo=apple&logoColor=white)
![Universal Binary](https://img.shields.io/badge/Universal_Binary-Apple_Silicon_%7C_Intel-1d4ed8?style=flat-square&logo=apple&logoColor=white)
![Version](https://img.shields.io/badge/Версия-1.0-475569?style=flat-square)
![Size](https://img.shields.io/badge/Размер-1.04_MB-0f766e?style=flat-square)
![License](https://img.shields.io/badge/Лицензия-Freeware-1f2937?style=flat-square)

[**Скачать Harmony-1.0.dmg**](https://github.com/iceumbra-pro/Harmony/releases/download/v1.0/Harmony-1.0.dmg) | [**Страница на сайте**](https://iceumbra-pro.github.io/harmony/) | [**YouTube**](https://www.youtube.com/@iceumbra-pro)

</div>

---

## О приложении

**Гармония (Harmony)** - это бесплатный, лёгкий и быстрый нативный аудиоплеер для macOS (**Universal Binary** - Apple Silicon (серия M): macOS 13 Ventura - 27 Golden Gate и выше; Intel: macOS 13 Ventura - 26 Tahoe).

Программа написана на чистом **Swift, SwiftUI, AppKit, AVFoundation и Accelerate** - без Electron, тяжёлых веб-движков, рекламы, подписок и скрытой телеметрии. Установщик весит всего **1.04 МБ**, мгновенно запускается и бережно расходует память и заряд батареи.

## Скриншоты

<p align="center">
  <img src="harmony-playing.png" alt="Гармония (Harmony) - аудиоплеер для macOS с FFT-анализатором спектра" width="760">
</p>

| Главное окно | Окно настроек |
| :---: | :---: |
| <img src="harmony-empty.png" alt="Главное окно аудиоплеера Гармония (Harmony) для macOS" width="440"> | <img src="harmony-settings.png" alt="Окно настроек Гармония (Harmony) - язык, цветовая тема и автообновление" width="250"> |

## Возможности

- **Поддержка Lossless и популярных форматов:** **MP3, FLAC, ALAC, WAV, AIFF, M4A, AAC, MP4, CAF**, а также плейлисты **M3U / M3U8**.
- **Чтение тегов и обложек:** отображает название, исполнителя, альбом, битрейт и встроенную обложку трека.
- **10 FFT-анализаторов спектра:** плавная визуализация звука в реальном времени (переключается кликом прямо по анализатору).
- **Удобные плейлисты:** несколько вкладок с переименованием, сортировка (по названию, длительности, битрейту, размеру и избранному), фильтр «Только избранное», поиск (`Cmd + F`), повтор (один трек / весь список), случайный порядок и защита от дублей.
- **3 языка интерфейса** (переключение без перезапуска): русский, украинский, английский.
- **3 цветовые темы:** синяя, изумрудная, розовая.
- **Полная интеграция с macOS:** клавиши мультимедиа, Пункт управления (*Сейчас играет*), открытие файлов из Finder («Открыть с помощью»), перетаскивание папок и треков, сохранение вкладок, позиции воспроизведения, громкости и размера окна между запусками.
- **Автопроверка обновлений** через GitHub Releases (можно выключить в настройках).

## Установка на macOS

1. Скачайте **`Harmony-1.0.dmg`** в разделе [**Releases**](https://github.com/iceumbra-pro/Harmony/releases/latest).
2. Откройте образ и перетащите **`Гармония.app`** в папку **Программы (Applications)**.
3. **Первый запуск (Gatekeeper):** попытайтесь открыть приложение, нажмите **Готово**, затем откройте *Системные настройки -> Конфиденциальность и безопасность -> Всё равно открыть* (на macOS 13-14 также работает правый клик -> *Открыть*).

**Проверка целостности (SHA-256):** выполните в Терминале `shasum -a 256 ~/Downloads/Harmony-1.0.dmg` и сравните результат со значением SHA-256 справа от файла в разделе Releases.

---

## English Overview - Native Audio Player for macOS

**Harmony (Гармония)** is a fast, lightweight, free native **audio player for macOS** (**Universal Binary** - Apple Silicon (M-series): macOS 13 Ventura - 27 Golden Gate and later; Intel: macOS 13 Ventura - 26 Tahoe). Built purely with **Swift, SwiftUI, AppKit, AVFoundation, and Accelerate** - zero Electron, zero ads, zero trackers, zero telemetry, packed into a **1.04 MB** installer.

- **Formats & metadata:** plays **MP3, FLAC, ALAC, WAV, AIFF, M4A, AAC, MP4, CAF**, and **M3U / M3U8** playlists, reading track title, artist, album, bitrate, and embedded cover art.
- **10 real-time FFT spectrum visualizers:** smooth live audio analysis; click the visualizer to switch styles.
- **Multi-tab playlists:** rename tabs, sort by title / duration / bitrate / size / favorites, filter favorites, instant search (`Cmd+F`), repeat (one / all), shuffle, and duplicate protection.
- **Customization & macOS integration:** 3 live languages (EN/UK/RU), 3 color themes (Blue, Emerald, Pink), hardware media keys, Control Center *Now Playing*, drag-and-drop folders/files, Finder *Open With*, full session restore (tabs, track position, volume, window size), and optional GitHub Releases update checks.

---

## Поддержка и обратная связь

- Страница на сайте: [iceumbra-pro.github.io/harmony/](https://iceumbra-pro.github.io/harmony/)
- YouTube (обзоры и обновления): [@iceumbra-pro](https://www.youtube.com/@iceumbra-pro)
- Почта (обратная связь и PayPal): `infiniti.enterprise@outlook.com` (копируется в один клик в окне настроек)
- Сообщить об ошибке или предложить идею: [GitHub Issues](https://github.com/iceumbra-pro/Harmony/issues)

> Все приложения IceUmbra полностью бесплатны и не содержат рекламы. Если наши приложения оказались для вас полезными и вам нравится то, что мы делаем, вы можете добровольно поддержать развитие проекта и выпуск новых версий через PayPal. Спасибо за вашу поддержку!

## Лицензия

**Freeware - Закрытый исходный код - Все права защищены © 2026 IceUmbra.**

Приложение бесплатно для скачивания и личного использования. Исходный код является закрытым. Модификация, распространение изменённых копий и коммерческая перепродажа без разрешения автора запрещены.
