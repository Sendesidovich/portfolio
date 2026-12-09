# Сайт-портфолио Sendesid

Одна страница без сборки и зависимостей: `index.html` + папка `images/`.

## Что можно менять в index.html

Места для правок помечены комментариями `<!-- EDIT: ... -->`:

- статус комиссий и число слотов (шапка);
- цены и блок Opening discount (раздел Pricing);
- условия (раздел Terms);
- теги и характеристики моделей (раздел Work);
- адрес картинки для превью ссылки (`og:image` в `<head>`).

## Файлы в images/

| Файл | Что это |
|---|---|
| `hero.webp` | главный рендер с ПРОЗРАЧНЫМ фоном, ~2000 px по ширине |
| `og.jpg` | картинка для превью ссылки в Discord и X, 1200×630 |
| `kurumi-tracking.mp4` + `.jpg` | видео (720p, без звука) и его обложка |
| `kurumi-front.jpg`, `kurumi-back.jpg`, `kurumi-face.jpg` | кадры галереи, вертикальные 2:3 |
| `nezuko-expressions.mp4` + `.jpg` | видео и его обложка |
| `nezuko-front.jpg`, `nezuko-back.jpg`, `nezuko-face.jpg` | кадры галереи, квадратные |

Если файла нет, на его месте появится пунктирная рамка с именем файла.

### Как заменить главный рендер

Сетка на первом экране видна за персонажем, потому что у `hero.webp`
прозрачный фон. Чтобы сделать свой: в Blender включи
Render Properties → Film → Transparent, сохрани PNG (RGBA) и положи его
как `images/hero.png`, а в `index.html` поменяй `hero.webp` на `hero.png`.

### Как подготовить видео

    ffmpeg -i запись.mp4 -an -vf "fps=30,scale=1280:-2" -c:v libx264 -crf 28 -pix_fmt yuv420p -movflags +faststart images/имя.mp4

Ориентир: до 6 МБ на ролик. Обложка — любой кадр из ролика в JPG с тем же именем.

## Сетка на первом экране

Рисуется скриптом в конце `index.html` (блок «Wireframe mesh behind the hero»).
Параметры в его начале: `CELL` — размер ячейки, `TILT` — наклон,
`RELIEF` — высота рельефа, `LINE` — цвет и прозрачность линий.

## Новая модель

Скопируй блок `<article class="project">...</article>` целиком и поменяй
название, имена файлов и характеристики. Для квадратных кадров у галереи
класс `gallery square`, для вертикальных — просто `gallery`.

## Выкладка на GitHub Pages

1. Создай публичный репозиторий с именем `<логин>.github.io`.
2. Залей в корень `index.html` и папку `images/`.
3. Settings → Pages → Source: Deploy from a branch → `main`, папка `/ (root)`.
4. Через 1–2 минуты сайт откроется по адресу `https://<логин>.github.io`.
5. В `index.html` впиши в `og:image` полный адрес:
   `https://<логин>.github.io/images/og.jpg`.
