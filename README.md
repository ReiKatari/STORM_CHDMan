<p align="center">
  <img src="logo.png" alt="STORM CHDMAN" width="128" height="128"/>
</p>

<h1 align="center">STORM CHDMAN</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%AF%D0%B7%D1%8B%D0%BA-Python_%2F_C%23-3b82f6?style=for-the-badge&logo=python&logoColor=white" alt="Язык Python / C#"/>
  <img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows_10_%2F_11_x64-06b6d4?style=for-the-badge" alt="Платформа Windows 10 / 11 x64"/>
  <img src="https://img.shields.io/badge/%D0%AF%D0%B4%D1%80%D0%BE-MAME_CHDMan-8b5cf6?style=for-the-badge" alt="Ядро MAME CHDMan"/>
  <img src="https://img.shields.io/badge/%D0%A4%D0%BE%D1%80%D0%BC%D0%B0%D1%82%D1%8B-ISO_%2F_CUE_%2F_BIN_%2F_GDI_%2F_CHD-10b981?style=for-the-badge" alt="Форматы ISO / CUE / BIN / GDI / CHD"/>
  <img src="https://img.shields.io/badge/%D0%9E%D1%87%D0%B5%D1%80%D0%B5%D0%B4%D1%8C-%D0%9C%D0%BD%D0%BE%D0%B3%D0%BE%D0%BF%D0%BE%D1%82%D0%BE%D1%87%D0%BD%D0%B0%D1%8F_%D0%BE%D0%B1%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%BA%D0%B0-f59e0b?style=for-the-badge" alt="Очередь Многопоточная обработка"/>
  <img src="https://img.shields.io/badge/%D0%90%D1%80%D1%85%D0%B8%D0%B2%D1%8B-ZIP_%2F_RAR_%2F_7Z-ec4899?style=for-the-badge" alt="Архивы ZIP / RAR / 7Z"/>
</p>

## Описание

**STORM CHDMAN** - графическая оболочка и автоматизированный менеджер очереди для консольной утилиты MAME CHDMan, предназначенный для пакетного сжатия, конвертации, извлечения и верификации образов оптических дисков (ISO, CUE/BIN, GDI, CDI, TOC, NRG, MDS/MDF) в формат CHD. Формат Compressed Hunks of Data обеспечивает сжатие без потерь с экономией до 50-70% дискового пространства и поддерживается современными эмуляторами ретро-консолей. Приложение сочетает многопоточную обработку, автоматическое определение игровой платформы по секторам, заголовкам и базам серийных номеров/хэшей, встроенную распаковку архивов ZIP, RAR и 7Z на лету, а также удобную работу с треем, логами и профилями настроек.

## Происхождение и форки

**STORM CHDMAN** создан как графическая оболочка и автоматизированный диспетчер очереди для консольной утилиты сжатия и конвертации образов дисков **CHDMan** от команды разработчиков **MAME** (MAMEDev). Репозиторий объединяет исходные Python-модули в каталоге `PythonVersion`, сценарии запуска `.bat` и `.ps1`, справочники профилей, серийных номеров и контрольных сумм (`presets.json`, `serials.json`, `hashes.json`), а также настольную сборку для Windows на базе WPF и MAME CHD Core.

## Описание технологического стека

- **Языки и сценарии**: Python (модули в `PythonVersion`), C# (.NET) для настольной графической оболочки Windows, а также вспомогательные скрипты PowerShell (`.ps1`) и Batch (`.bat`).
- **Графический интерфейс**: Windows Presentation Foundation (WPF), XAML, поддержка Drag and Drop, асинхронный диспетчер очереди и контроллер системного трея.
- **Ядро сжатия**: MAME `chdman.exe` с поддержкой алгоритмов LZMA, FLAC, ZLIB, Huffman и Zstandard.
- **Парсинг и каталоги**: встроенный разбор CUE/BIN, GDI (Dreamcast), ISO 9660 и DAT-файлов Redump/No-Intro, а также JSON-конфигурации `presets.json`, `serials.json`, `hashes.json` и `settings.json`.
- **Работа с архивами**: встроенная автоматическая распаковка входящих архивов ZIP, RAR и 7Z перед передачей образов в очередь обработки.

## Ключевые возможности

- **Многопоточная пакетная обработка**: параллельная конвертация, извлечение и проверка сотен образов дисков с эффективным использованием многоядерных процессоров.
- **Автоматическое определение платформы**: распознавание целевой консоли по структуре секторов, заголовкам образов и справочникам `serials.json` и `hashes.json` с выбором профиля компрессии (CD, DVD или GD-ROM).
- **Все основные режимы CHDMan**: поддержка `createcd` (CUE/BIN/TOC со сжатием аудиодорожек во FLAC), `createdvd` (DVD ISO), а также `extractcd` и `extractdvd` для обратного извлечения в ISO или CUE/BIN.
- **Умные папки назначения**: автоматическая сортировка готовых CHD-файлов по индивидуальным каталогам целевых платформ согласно пресетам.
- **Прямая работа с архивами**: автоматическое извлечение образов из ZIP, RAR и 7Z на лету перед конвертацией с последующей очисткой временных файлов.
- **Интеграция с треем и логами**: сворачивание и закрытие в системный трей, настраиваемый размер шрифта консоли вывода и звуковое оповещение о завершении очереди (`notification.wav`).

## Поддерживаемые платформы и форматы

- **Операционные системы**: Windows 10 и Windows 11 (x64), а также запуск Python-версии со скриптами `.bat` и `.ps1`.
- **Поддерживаемые форматы образов**: CUE, BIN, ISO, GDI, CDI, TOC, NRG, MDS/MDF и CHD.
- **Игровые консоли**: Sony PlayStation 1 (PS1), PlayStation 2 (PS2), PlayStation Portable (PSP), Sega Dreamcast, Sega Saturn, Sega CD / Mega-CD, 3DO Interactive Multiplayer, PC Engine CD / TurboGrafx-CD, Neo Geo CD, PC-FX, Amiga CD32 и аркадные системы MAME.
- **Поддерживаемые эмуляторы и фронтенды**: PCSX2, AetherSX2, NetherSX2, DuckStation, SwanStation, Beetle PSX, Mednafen, PPSSPP, Flycast, Redream, YabaSanshiro, Kronos, Opera / 4DO, Genesis Plus GX, Picodrive, RetroArch (CHD-ядра), Batocera, RetroBat, EmuDeck и LaunchBox.

## Установка и запуск

- **Скачивание готовой сборки**: откройте раздел **Releases** репозитория на GitHub и загрузите исполняемый файл `STORM_CHDMan.exe` (или доступный архив формата `Portable.zip` / `Setup.exe`).
- **Запуск без сложной настройки**: утилита `chdman.exe` и базовые файлы конфигурации (`presets.json`, `settings.json`, `serials.json`, `hashes.json`) уже включены и подготовлены к работе.
- **Запуск из исходников на Python**: клонируйте репозиторий, убедитесь в наличии Python и запустите оболочку через `stormchdman.bat` или `stormchdman.ps1` (исходные модули размещены в `PythonVersion`).
- **Старт обработки**: перетащите файлы или папки с образами дисков и архивами в окно программы (Drag and Drop) и запустите очередь конвертации.

## Благодарности

- **Программы и утилиты**: команда MAME Development Team (MAMEDev), Nicola Salmoria, Aaron Giles и контрибьюторы MAME за создание эталонного формата CHD и консольной утилиты chdman.
- **Эмуляторы и сообщества**: разработчики PCSX2 (Refraction, stenzek, PSI), DuckStation (stenzek), Flycast (flyinghead), AetherSX2 и NetherSX2 (Trixarian), PPSSPP (Henrik Rydgard), а также сообщества Redump и No-Intro за эталонные DAT-базы.
- **Технологии и библиотеки**: MAME CHD Core (алгоритмы LZMA, FLAC, ZLIB, Huffman и Zstandard), Python, .NET WPF и встроенные парсеры таблиц оптических дисков.
- **Дизайн-система и экосистема**: единые стандарты интерфейса и автоматизации STORM TEAM.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Grafische Oberflaeche fuer verlustfreie Stapelkomprimierung, Konvertierung und Pruefung optischer Disc-Images im CHD-Format.**

- Parallele Stapelverarbeitung zum Komprimieren, Konvertieren und Pruefen hunderter Disc-Images.
- Automatische Plattformerkennung anhand von Sektorstrukturen, Headern und Seriennummern-Datenbanken.
- Direktes Entpacken von ZIP-, RAR- und 7Z-Archiven im laufenden Betrieb inklusive Bereinigung.
- Intelligente Zielordner-Sortierung fertiger CHD-Dateien nach den jeweiligen Zielsystemen.
- System-Tray-Steuerung, anpassbare Konsolenausgabe und akustische Benachrichtigung nach Abschluss.

Laden Sie `STORM_CHDMan.exe` aus den GitHub Releases herunter oder starten Sie `stormchdman.bat` und ziehen Sie Disc-Images per Drag-and-Drop ins Fenster.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**A graphical batch manager for lossless CHD compression, conversion, extraction, and verification of optical disc images.**

- Multi-threaded batch queue to compress, convert, extract, and verify hundreds of disc images in parallel.
- Automatic console platform detection via sector layouts, headers, serials, and hash databases for CD, DVD, and GD-ROM profiles.
- On-the-fly extraction of ZIP, RAR, and 7Z archives prior to CHD processing with automatic temporary cleanup.
- Smart destination routing that organizes converted CHD files into platform-specific folders.
- System tray integration, configurable output console font sizing, and audio completion alerts.

Download `STORM_CHDMan.exe` from GitHub Releases or launch via `stormchdman.bat`, then drag and drop disc images into the window.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Interfaz grafica para compresion sin perdidas, conversion, extraccion y verificacion por lotes de imagenes opticas en formato CHD.**

- Procesamiento por lotes multihilo para comprimir, convertir y verificar cientos de imagenes de disco en paralelo.
- Deteccion automatica de la consola mediante sectores, encabezados y bases de datos para perfiles CD, DVD y GD-ROM.
- Descompresion automatica de archivos ZIP, RAR y 7Z al vuelo con limpieza de ficheros temporales.
- Organizacion inteligente de los archivos CHD generados en carpetas especificas por plataforma.
- Integracion con la bandeja del sistema, registro configurable y avisos sonoros al completar la cola.

Descargue `STORM_CHDMan.exe` desde GitHub Releases o ejecute `stormchdman.bat` y arrastre las imagenes de disco a la ventana.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Interface graphique de gestion par lots pour la compression sans perte, la conversion et la verification d images disque au format CHD.**

- Traitement par lots multithread pour compresser, convertir, extraire et verifier des centaines d images disque.
- Detection automatique de la console cible via les secteurs et bases de reference pour les profils CD, DVD et GD-ROM.
- Extraction a la volee des archives ZIP, RAR et 7Z avant conversion avec suppression des fichiers temporaires.
- Tri intelligent des fichiers CHD generes dans des dossiers dedies par plateforme.
- Reduction dans la zone de notification, journal personnalisable et alerte sonore en fin de file.

Telechargez `STORM_CHDMan.exe` depuis GitHub Releases ou lancez `stormchdman.bat`, puis glissez-deposez vos images disque dans la fenetre.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Interfaccia grafica per la compressione senza perdita, conversione e verifica batch di immagini ottiche in formato CHD.**

- Elaborazione batch multi-thread per comprimere, convertire e verificare centinaia di immagini disco in parallelo.
- Rilevamento automatico della console tramite struttura dei settori e database per profili CD, DVD e GD-ROM.
- Estrazione al volo di archivi ZIP, RAR e 7Z prima della conversione con pulizia automatica dei file temporanei.
- Ordinamento intelligente dei file CHD risultanti in cartelle dedicate per ogni piattaforma.
- Integrazione con la barra di sistema, console di log regolabile e avvisi sonori al termine della coda.

Scarica `STORM_CHDMan.exe` da GitHub Releases oppure avvia `stormchdman.bat` e trascina le immagini disco nella finestra.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Interface grafica para compressao sem perdas, conversao, extracao e verificacao em lote de imagens opticas no formato CHD.**

- Processamento em lote multithread para comprimir, converter e verificar centenas de imagens de disco em paralelo.
- Deteccao automatica da plataforma por setores e bancos de referencia para perfis CD, DVD e GD-ROM.
- Extracao instantanea de arquivos ZIP, RAR e 7Z antes da conversao com limpeza automatica de temporarios.
- Organizacao inteligente dos arquivos CHD gerados em pastas individuais por console.
- Integracao com a bandeja do sistema, log configuravel e notificacao sonora ao concluir a fila.

Baixe `STORM_CHDMan.exe` na pagina Releases ou execute `stormchdman.bat` e arraste as imagens de disco para a janela.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**Giao dien do hoa quan ly hang loat cho viec nen khong mat du lieu, chuyen doi va kiem tra anh dia quang sang dinh dang CHD.**

- Xu ly hang loat da luong de nen, chuyen doi va kiem tra hang tram tep anh dia song song.
- Tu dong nhan dien he may console qua cau truc sector va co so du lieu cho ho so CD, DVD hoac GD-ROM.
- Giai nen truc tiep cac tep ZIP, RAR va 7Z truoc khi chuyen doi va tu dong don dep tep tam.
- Tu dong phan loai tep CHD dau ra vao thu muc rieng cho tung nen tang may choi game.
- Tich hop khay he thong, tuy chinh co chu nhat ky va am thanh thong bao khi hoan tat hang doi.

Tai `STORM_CHDMan.exe` tu muc GitHub Releases hoac khoi chay qua `stormchdman.bat`, sau do keo tha anh dia vao cua so chuong trinh.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Графічная абалонка для пакетнага сціскання, канвертацыі і праверкі вобразаў аптычных дыскаў у фармат CHD.**

- Шматструменная пакетная апрацоўка соцень вобразаў дыскаў паралельна.
- Аўтаматычнае вызначэнне гульнявой платформы і падбор профілю сціскання CD, DVD або GD-ROM.
- Прамая распакоўка архіваў ZIP, RAR і 7Z на ляту з аўтаматычнай ачысткай часовых файлаў.
- Разумнае сартаванне гатовых файлаў CHD па асобных тэчках мэтавых платформаў.
- Згортванне ў сістэмны трэй, наладжвальны лог вываду і гукавое апавяшчэнне аб завяршэнні чаргі.

Спампуйце `STORM_CHDMan.exe` са старонкі Releases або запусціце скрыпт `stormchdman.bat` і перацягніце вобразы дыскаў у акно праграмы.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Графическая оболочка для пакетного сжатия без потерь, конвертации, извлечения и проверки образов оптических дисков в формат CHD.**

- Многопоточная пакетная обработка сотен образов дисков с полной загрузкой ядер процессора.
- Автоматическое определение консоли и подбор оптимального профиля сжатия CD, DVD или GD-ROM.
- Прямая распаковка архивов ZIP, RAR и 7Z на лету с автоматической очисткой временных файлов.
- Умная сортировка выходных CHD-файлов по индивидуальным папкам целевых платформ.
- Сворачивание в системный трей, настраиваемый шрифт консоли вывода и звуковое оповещение.

Скачайте `STORM_CHDMan.exe` со страницы Releases или запустите `stormchdman.bat`, затем перетащите образы дисков в окно программы.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Графічна оболонка для пакетного стиснення без втрат, конвертації, вилучення та перевірки образів оптичних дисків у формат CHD.**

- Багатопотокова пакетна обробка сотень образів дисків паралельно з повним завантаженням ядер процесора.
- Автоматичне визначення ігрової консолі та вибір оптимального профілю стиснення CD, DVD або GD-ROM.
- Пряме розпакування архівів ZIP, RAR і 7Z на льоту з подальшим очищенням тимчасових файлів.
- Розумне сортування вихідних файлів CHD по окремих теках цільових платформ.
- Інтеграція із системним треєм, налаштування журналу виведення та звукові сповіщення про завершення черги.

Завантажте `STORM_CHDMan.exe` зі сторінки Releases або запустіть `stormchdman.bat` і перетягніть образи дисків у вікно програми.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**بغیر نقصان کے CHD فارمیٹ میں آپٹیکل ڈسک امیجز کی بیچ کمپریشن، تبدیلی اور تصدیق کے لیے ایک گرافیکل انٹرفیس۔**

- سینکڑوں ڈسک امیجز کو بیک وقت کمپریس، تبدیل اور تصدیق کرنے کے لیے ملٹی تھریڈڈ بیچ پروسیسنگ۔
- سیکٹر ساخت اور ڈیٹابیس کی مدد سے کنسول پلیٹ فارم اور CD یا DVD یا GD-ROM پروفائل کی خودکار شناخت۔
- تبدیلی سے پہلے ZIP، RAR اور 7Z آرکائیوز کو براہ راست کھولنا اور عارضی فائلوں کی خودکار صفائی۔
- تیار شدہ CHD فائلوں کو ہر پلیٹ فارم کے لیے الگ فولڈرز میں خودکار طریقے سے ترتیب دینا۔
- سسٹم ٹرے کنٹرول، قابل ترتیب آؤٹ پٹ لاگ اور قطار مکمل ہونے پر آواز کی اطلاع۔

GitHub Releases سے `STORM_CHDMan.exe` ڈاؤن لوڈ کریں یا `stormchdman.bat` چلائیں اور ڈسک امیجز کو ونڈو میں ڈریگ اینڈ ڈراپ کریں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**واجهة رسومية ذكية لإدارة وتحويل صور الأقراص البصرية إلى صيغة CHD المضغوطة بدون فقدان للبيانات.**

- معالجة دفعية متعددة الخيوط لضغط واستخراج مئات صور الأقراص بالتوازي.
- التعرف التلقائي على منصة اللعب واختيار ملف الضغط الأنسب لأقراص CD وDVD وGD-ROM.
- فك ضغط أرشيفات ZIP وRAR و7Z تلقائيا أثناء العمل مع تنظيف الملفات المؤقتة.
- فرز ذكي لملفات CHD الناتجة داخل مجلدات مخصصة لكل منصة.
- التكامل مع شريط النظام وسجلات الإخراج والتنبيهات الصوتية عند انتهاء المهام.

قم بتنزيل `STORM_CHDMan.exe` من صفحة Releases أو شغّل المشروع عبر `stormchdman.bat`، ثم اسحب صور الأقراص إلى النافذة لبدء التحويل.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**बिना गुणवत्ता हानि के ऑप्टिकल डिस्क इমেज को CHD फॉर्मेट में बैच कंप्रेस, कन्वर्ट और सत्यापित करने का ग्राफिकल टूल।**

- सैकड़ों डिस्क इमेज को एक साथ कंप्रेस, कन्वर्ट और वेरिफाई करने के लिए मल्टी-थ्रेडेड बैच प्रोसेसिंग।
- सेक्टर संरचना और डेटाबेस के आधार पर कंसोल प्लेटफॉर्म तथा CD, DVD या GD-ROM प्रोफाइल की स्वचालित पहचान।
- रूपांतरण से पहले ZIP, RAR और 7Z आर्काइव को सीधे अनपैक करना और अस्थायी फाइलों की स्वचालित सफाई।
- तैयार CHD फाइलों को लक्ष्य प्लेटफॉर्म के अनुसार अलग-अलग फोल्डरों में स्वचालित रूप से व्यवस्थित करना।
- सिस्टम ट्रे नियंत्रण, कस्टमाइज़ेबल आउटपुट लॉग और कार्य पूरा होने पर ध्वनि सूचना।

GitHub Releases से `STORM_CHDMan.exe` डाउनलोड करें या `stormchdman.bat` से चलाएं और डिस्क इमेज विंडो में ड्रैग-एंड-ड्रॉप करें।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**ক্ষতিহীন CHD ফরম্যাটে অপটিক্যাল ডিস্ক ইমেজ ব্যাচ কম্প্রেশন, রূপান্তর এবং যাচাইয়ের জন্য একটি আধুনিক GUI।**

- একসাথে শত শত ডিস্ক ইমেজ রূপান্তর ও যাচাই করার জন্য মাল্টি-থ্রেডেড ব্যাচ প্রসেসিং।
- সেক্টর ও হেডার বিশ্লেষণ করে স্বয়ংক্রিয়ভাবে কনসোল প্ল্যাটফর্ম এবং CD/DVD/GD-ROM প্রোফাইল শনাক্তকরণ।
- রূপান্তরের আগে ZIP, RAR এবং 7Z আর্কাইভ স্বয়ংক্রিয়ভাবে আনপ্যাক ও অস্থায়ী ফাইল পরিষ্কার করা।
- প্রতিটি কনসোল প্ল্যাটফর্মের জন্য আলাদা ফোল্ডারে তৈরি হওয়া CHD ফাইল স্বয়ংক্রিয়ভাবে সাজিয়ে রাখা।
- সিস্টেম ট্রে ইন্টিগ্রেশন, কাস্টমাইজযোগ্য আউটপুট লগ এবং কাজ শেষে সাউন্ড নোটিফিকেশন।

GitHub Releases থেকে `STORM_CHDMan.exe` ডাউনলোড করুন অথবা `stormchdman.bat` চালু করে ডিস্ক ইমেজ উইন্ডোতে ড্র্যাগ অ্যান্ড ড্রপ করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**光学ディスクイメージを可逆圧縮CHD形式へ一括変換・展開・検証するためのGUIフロントエンドです。**

- マルチスレッドのバッチキューにより、数百枚のディスクイメージを並列で圧縮・変換・検証します。
- セクタ構造やデータベースから対応コンソールを自動判別し、最適なCD/DVD/GD-ROMプロファイルを選択します。
- ZIP・RAR・7Zアーカイブをオンザフライで展開して変換し、一時ファイルを自動削除します。
- 変換後のCHDファイルをプラットフォーム別のフォルダへ自動的に振り分けます。
- システムトレイ常駐、ログフォントサイズ調整、キュー完了時のサウンド通知に対応しています。

GitHub Releasesから`STORM_CHDMan.exe`をダウンロードするか`stormchdman.bat`を起動し、ディスクイメージをウィンドウへドラッグ&ドロップしてください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**用于批量无损压缩、转换、提取和校验光盘镜像为 CHD 格式的图形化管理前端。**

- 多线程批处理队列，可并行压缩、转换、解包并校验数百个光盘镜像。
- 通过扇区结构与数据库自动识别主机平台，并匹配 CD、DVD 或 GD-ROM 压缩配置。
- 转换前即时解压 ZIP、RAR 和 7Z 压缩包，并在完成后自动清理临时文件。
- 智能目录分类功能，可将生成的 CHD 文件自动归类到对应平台文件夹。
- 支持系统托盘驻留、输出控制台字体大小调整及队列完成提示音。

从 GitHub Releases 下载 `STORM_CHDMan.exe` 或运行 `stormchdman.bat`，然后将光盘镜像拖入窗口即可开始处理。

</div>

</details>
