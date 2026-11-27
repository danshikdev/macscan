# macscan

**CLI-сканер в PDF для macOS. Работает, когда фирменный драйвер Canon / Epson / HP не ставится.**
**macOS үшін PDF-ке сканерлеуге арналған CLI. Canon / Epson / HP драйвері орнамағанда істейді.**
**CLI scanner → PDF for macOS. Works when vendor Canon / Epson / HP drivers fail to install.**

Протестировано на **Canon PIXMA G2010** (USB) на macOS 26 Tahoe / Apple Silicon M3. Через open-source SANE `pixma` backend работает со многими Canon PIXMA (G1010, G2010, G2012, G3010, G3020, G4010, MG2500, MG3000, MX, MP, E-series), Epson, HP МФУ.

---

## 🇷🇺 Для кого это

Если у тебя Canon PIXMA G2010 / G3020 / G1010 / G4010 (или любая другая G-серия) на macOS 15 Sequoia / macOS 26 Tahoe, и ты видишь любое из этого:

- **«Этот принтер не может подключиться к операционной системе или браузеру на вашем устройстве»** на `ij.start.canon`
- Принтер печатает, но **сканер не появляется в «Захват изображений» (Image Capture)**
- Preview → File → Import from Scanner пустой
- Canon IJ Scan Utility не запускается / не находит принтер
- MP Drivers не ставятся на Apple Silicon (M1/M2/M3/M4)

Эта утилита решает задачу за 2 команды — без фирменного драйвера, через open-source SANE.

### Установка (RU)

```bash
brew install sane-backends img2pdf
git clone https://github.com/danshikdev/macscan.git
cd macscan && chmod +x macscan
sudo cp macscan /usr/local/bin/
```

### Использование (RU)

```bash
macscan                                 # 1 цветная страница, 300 dpi → ~/Desktop/scan_*.pdf
macscan -m Gray -r 200 -o report.pdf    # ч/б, 200 dpi, свой путь
macscan -p 5                            # 5-страничный PDF, между страницами жмёшь Enter
macscan -l                              # список найденных сканеров
macscan -h                              # вся справка
```

---

## 🇰🇿 Кімге арналған

Егер сізде Canon PIXMA G2010 / G3020 / G1010 / G4010 (немесе кез-келген G-сериясы) macOS 15 Sequoia / macOS 26 Tahoe-де болса, және төмендегілерді көрсеңіз:

- `ij.start.canon` сайтында **«Бұл принтер құрылғыңыздағы операциялық жүйеге немесе браузерге қосыла алмайды»** қатесі
- Принтер басып шығарады, бірақ **сканер «Image Capture» бағдарламасында көрінбейді**
- Canon IJ Scan Utility іске қосылмайды / принтерді таппайды
- MP Drivers Apple Silicon-ға (M1/M2/M3/M4) орнамайды

Бұл құрал мәселені фирмалық драйверсіз, open-source SANE арқылы шешеді.

### Орнату (KZ)

```bash
brew install sane-backends img2pdf
git clone https://github.com/danshikdev/macscan.git
cd macscan && chmod +x macscan
sudo cp macscan /usr/local/bin/
```

### Пайдалану (KZ)

```bash
macscan                                 # 1 түрлі-түсті бет, 300 dpi → ~/Desktop/
macscan -m Gray -r 200 -o report.pdf    # ақ-қара, 200 dpi
macscan -p 5                            # 5 беттік PDF
macscan -l                              # сканерлер тізімі
```

---

## 🇬🇧 Who this is for

If you have a Canon PIXMA G2010 / G3020 / G1010 / G4010 (or any G-series) on macOS 15 Sequoia / macOS 26 Tahoe and you see any of this:

- **"This printer cannot connect to the operating system or browser on your device"** on `ij.start.canon`
- Printer prints fine but **scanner does not appear in Image Capture**
- Preview → File → Import from Scanner is empty
- Canon IJ Scan Utility doesn't launch / doesn't find the printer
- MP Drivers fail to install on Apple Silicon (M1/M2/M3/M4)

This tool fixes it in 2 commands — no vendor driver, open-source SANE under the hood.

### Install (EN)

```bash
brew install sane-backends img2pdf
git clone https://github.com/danshikdev/macscan.git
cd macscan && chmod +x macscan
sudo cp macscan /usr/local/bin/
```

### Usage (EN)

```bash
macscan                                 # 1 color page, 300 dpi → ~/Desktop/scan_*.pdf
macscan -m Gray -r 200 -o report.pdf    # grayscale, 200 dpi, custom path
macscan -p 5                            # 5-page PDF, press Enter between pages
macscan -l                              # list detected scanners
macscan -h                              # full help
```

---

## Флаги / Опциялар / Options

| Flag | Description | Default |
|------|-------------|---------|
| `-o FILE` | Output PDF path | `~/Desktop/scan_YYYYMMDD_HHMMSS.pdf` |
| `-m MODE` | `Color` / `Gray` / `Lineart` | `Color` |
| `-r DPI`  | Resolution (75/150/300/600) | `300` |
| `-p N`    | Number of pages | `1` |
| `-d DEV`  | Device id from `-l` | first found |
| `-l`      | List scanners | — |
| `-h`      | Help | — |
| `-v`      | Version | — |

## Supported printers / Поддерживаемые принтеры / Қолдау көрсетілетін принтерлер

Полный список поддерживаемых SANE `pixma` backend моделей: http://www.sane-project.org/sane-mfgs.html

Проверено пользователями / Пайдаланушылар растады / User-confirmed:
- Canon PIXMA G2010 ✅ (macOS 26 Tahoe, Apple Silicon M3)

Должно работать / Істеуі керек / Should work:
- Canon PIXMA G-series: G1010, G2010, G2012, G3010, G3020, G4010
- Canon PIXMA MG-series: MG2500, MG3000, MG3600
- Canon PIXMA MX, MP, E-series
- Многие Epson, HP МФУ с поддержкой SANE

---

## License

MIT — see [LICENSE](LICENSE).

---

<sub>**Keywords for search:** Canon G2010 macOS driver, Canon G2010 драйвер macOS, Canon G2010 Mac драйвері, Canon PIXMA scanner macOS Tahoe, Canon PIXMA scanner Sequoia, ij.start.canon не подключается, ij.start.canon не работает, Этот принтер не может подключиться, Canon scanner Apple Silicon, Canon M1 M2 M3 scan, Image Capture не видит сканер, Захват изображений Canon, macOS scanner CLI, scan to PDF terminal macOS, SANE Canon PIXMA, Canon G3020 драйвер mac, Canon G1010 Mac, сканер макос ком строка, PDF сканер терминал макос, Canon сканер Apple Silicon M3, принтер не подключается ij.start.canon, Canon IJ Scan Utility не работает macOS, MP Drivers Apple Silicon</sub>
