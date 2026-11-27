# macscan

Простой CLI-сканер в PDF для macOS. Работает там, где «Захват изображений» (Image Capture) не видит принтер — через open-source драйверы SANE.

Протестировано на Canon PIXMA G2010 (USB) на macOS 26 (Tahoe, Apple Silicon). Должно работать с большинством Canon / Epson / HP МФУ, которые поддерживает SANE.

## Установка

```bash
brew install sane-backends img2pdf
git clone https://github.com/danshikdev/macscan.git
cd macscan
chmod +x macscan
sudo cp macscan /usr/local/bin/      # или просто ./macscan из папки
```

## Использование

```bash
macscan                                 # 1 цветная страница, 300 dpi → ~/Desktop/scan_*.pdf
macscan -m Gray -r 200 -o report.pdf    # ч/б, 200 dpi, свой путь
macscan -p 5                            # 5-страничный PDF, между страницами жмёшь Enter
macscan -l                              # список доступных сканеров
macscan -h                              # вся справка
```

### Флаги

| Флаг | Описание | По умолчанию |
|------|----------|--------------|
| `-o FILE` | Путь к выходному PDF | `~/Desktop/scan_YYYYMMDD_HHMMSS.pdf` |
| `-m MODE` | `Color` / `Gray` / `Lineart` | `Color` |
| `-r DPI`  | Разрешение (75/150/300/600) | `300` |
| `-p N`    | Количество страниц | `1` |
| `-d DEV`  | ID устройства из `-l` | первый найденный |
| `-l`      | Показать сканеры | — |
| `-h`      | Справка | — |
| `-v`      | Версия | — |

## Зачем

Image Capture и Preview на macOS требуют фирменный Scanner Driver от производителя. Для Canon G-серии (G2010/G3020 и др.) официальный веб-установщик `ij.start.canon` на свежих macOS часто падает с «принтер не может подключиться». SANE через Homebrew ставится одной командой и просто работает.

## Лицензия

MIT
