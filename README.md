# OBS Scene Panel — «Оформление» и Motion FX для OBS Studio

Две бесплатные док-панели прямо внутри окна **OBS Studio**, работающие от одной фоновой службы.

👉 **[Скачать последнюю версию (Windows и Mac)](https://github.com/ValjuhaFF/obs-scene-panel-releases/releases/latest)**

Внутри каждого архива уже есть всё нужное для запуска (встроенный движок Node.js), подробная **`Инструкция.pdf`** с картинками и памятка **`Для ИИ-помощника.md`** (если хотите настроить панель с помощью Claude, Codex или Gemini).

![Общий вид OBS Studio с док-панелью «Оформление» и круглой вебкой](assets/obs-overview.png)

---

## Что умеют панели

### 1. Док «Оформление» (вебка и стингеры)
- **Форма и вид вебки в пару щелчков:** круг или скруглённая рамка, мягкий край (растушёвка), кадрирование и зум, тень, обводка, свечение, быстрое размытие.
- **«Мои стили» и «Назад / Повторить»:** сохраняйте готовые стили и применяйте их к другим камерам и сценам; правки можно делать прямо во время эфира.
- **Плавный переезд камеры между сценами:** автоматическая связка через плагин Move.
- **Вкладка «Стингеры»:** ролики с прозрачным фоном (`.webm` VP9 или `.mov` ProRes 4444) поверх перехода **без слома Move**. Можно задать разные ролики для разных пар сцен, просматривать их прямо в доке и проверять в OBS кнопкой `▶`.

### 2. Док «Motion FX» (движения и цветокоррекция)
- **Живая камера на видеокарте:** наезд по настраиваемой кривой (с точкой наезда по клику на кадр и режимом «остаться после наезда»), тряска, панорама, медленный слайдер и поворот. Движения можно запускать вместе и плавно останавливать.
- **Цветокоррекция и «Виды»:** круги Lift / Gamma / Gain / Offset, кривые, HSL, «До / после», готовые пресеты цвета с плавным переходом и экспорт `.cube` LUT.
- **Управление во время эфира:** готовые адреса для кнопок **Stream Deck** и генератор скрипта горячих клавиш для OBS.

<table>
  <tr>
    <td align="center" valign="top" width="33%">
      <img src="assets/panel-stingers.png" alt="Вкладка «Стингеры»" width="280"><br>
      <sub><b>Стингеры поверх Move</b></sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="assets/fx-motion.png" alt="Motion FX — Движения" width="280"><br>
      <sub><b>Motion FX: наезд и движения</b></sub>
    </td>
    <td align="center" valign="top" width="33%">
      <img src="assets/fx-looks.png" alt="Motion FX — Виды цвета" width="280"><br>
      <sub><b>Motion FX: виды и цвет</b></sub>
    </td>
  </tr>
</table>

### 3. Обновление в один щелчок (с версии 0.39.0)
После первой установки скачивать архивы вручную больше не нужно: нажмите на номер версии в шапке любого дока (`0.39.0 ↻`). Когда выйдет новая версия, кнопка подсветится — откроется список изменений и кнопка **«Установить»**. Все стили, история, виды и стингеры сохраняются; во время эфира или записи установка заблокирована; при сбое панель автоматически откатится на прежнюю рабочую версию.

<p align="center">
  <img src="assets/panel-updater.png" alt="Карточка обновления в шапке дока" width="360">
</p>

---

## Что нужно для работы

- **Windows 10 / 11 (64-бит)** или **Mac на Apple Silicon (M1–M4, macOS 13.5+)**.
- **OBS Studio 33** или новее (с включённым встроенным сервером WebSocket).
- **5 бесплатных плагинов OBS** — они не входят в архив и скачиваются напрямую со страниц авторов:

| Плагин | Для чего нужен | Официальная страница автора |
|---|---|---|
| **Move** | Плавный переезд камеры между сценами | [Exeldro · obs-move-transition](https://github.com/exeldro/obs-move-transition/releases) |
| **Advanced Masks** | Форма вебки, мягкий край, кадрирование | [FiniteSingularity · obs-advanced-masks](https://github.com/FiniteSingularity/obs-advanced-masks/releases) |
| **Stroke Glow Shadow** | Тень, обводка, свечение | [FiniteSingularity · obs-stroke-glow-shadow](https://github.com/FiniteSingularity/obs-stroke-glow-shadow/releases) |
| **Composite Blur** | Размытие | [FiniteSingularity · obs-composite-blur](https://github.com/FiniteSingularity/obs-composite-blur/releases) |
| **Shader Filter** | Motion FX (наезд, движения, цвет) | [Exeldro · obs-shaderfilter](https://github.com/exeldro/obs-shaderfilter/releases) |

---

## Быстрый старт

1. Откройте [страницу последнего релиза](https://github.com/ValjuhaFF/obs-scene-panel-releases/releases/latest) и скачайте архив для вашей системы:
   - Windows: `OBS-Scene-Panel-…-windows.zip`
   - Mac (M1–M4): `OBS-Scene-Panel-…-mac-arm64.zip`
   *(Файлы `.ospkg` и `latest.json` — служебные для кнопки автообновления, скачивать их вручную не нужно.)*
2. Распакуйте архив (`C:\OBS Scene Panel` на Windows или `~/OBS Scene Panel` на Mac).
3. Откройте **`Инструкция.pdf`** (настройка занимает ~15 минут один раз) — либо откройте в папке ИИ-помощника и напишите: *«Прочитай файл Для ИИ-помощника.md и настрой панель»*.

---

<sub>OBS Scene Panel — независимый бесплатный инструмент для OBS Studio. Не связан с OBS Project и авторами перечисленных плагинов. Встроенный движок Node.js распространяется по лицензии MIT (файл `LICENSE` внутри архива).</sub>
