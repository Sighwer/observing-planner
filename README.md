# Observing Planner

An observing planner for visual astronomers: what is up tonight, how it will look in your eyepiece and what you have already seen. Works offline on Android and Windows.

**[Download the latest version](../../releases/latest)**

![Sky map](sky.png)

- Sky map, best time for each object and a plan for the night
- Atlas of Messier, Caldwell and other objects with a sketch of the view through your telescope
- Telescope calculator: magnification, field of view and exit pupil for your own telescopes, eyepieces, reducers and Barlows
- 3D Solar System with moons and rings, 3D Milky Way and nearby galaxies
- Telescope control (experimental, [read this first](#telescope-control-read-this-first)): Celestron, Sky-Watcher, LX200 and, on Windows, ASCOM mounts
- English, Español, Русский, Українська, 简体中文

![Object page](object.png)
![Solar System in 3D](solar-system.png)
![Milky Way in 3D](milky-way.png)

## Install

**Android 8 or newer.** Download the `.apk`, open it and allow installation from this source when Android asks.

**Windows 10 or 11.** Download the `.zip`, unpack it and run `Observing Planner.exe`. Windows may warn about an unknown publisher: click *More info*, then *Run anyway*.

Your log and settings are stored only on your device.

## Telescope control: read this first

The program is still in development, and telescope control is experimental. The program only sends the target coordinates to the mount. It does not know the size of your tube, your tripod or your cables, so **it cannot stop the tube from hitting the mount or the tripod**.

- Set the slew and meridian limits in your hand controller or driver.
- Align the mount first. Check that the tube clears the tripod and leave some slack in the cables.
- Stay next to the mount while it moves and keep a hand on the power switch. If the connection drops while the mount is moving, the stop command may not arrive.
- Never point the telescope or its finder at or near the Sun without a certified full-aperture solar filter.

You use telescope control at your own risk. Everything else, such as the sky map, the atlas and the calculator, works without a mount and moves nothing.

## Установка

**Android 8 и новее.** Скачайте файл `.apk`, откройте его и разрешите установку из этого источника, когда спросит Android.

**Windows 10 или 11.** Скачайте архив `.zip`, распакуйте и запустите `Observing Planner.exe`. Windows может предупредить о неизвестном издателе: нажмите «Подробнее», затем «Выполнить в любом случае».

Журнал и настройки хранятся только на вашем устройстве.

## Управление телескопом: прочитайте до подключения

Программа еще в разработке, а управление телескопом экспериментальное. Программа только передает монтировке координаты цели. Она не знает размеров вашей трубы, штатива и кабелей, поэтому **не может остановить трубу перед ударом о монтировку или штатив**.

- Настройте ограничения наведения и меридиана в пульте или в драйвере.
- Сначала выровняйте монтировку. Проверьте, что труба не задевает штатив, и оставьте запас кабелей.
- Во время движения стойте рядом и держите руку у выключателя питания. Если связь пропадет, пока монтировка движется, команда «стоп» может не дойти.
- Никогда не наводите телескоп или искатель на Солнце или рядом с ним без сертифицированного солнечного фильтра на объективе.

Управлением телескопом вы пользуетесь на свой страх и риск. Карта неба, справочник и калькулятор работают без монтировки и ничего не двигают.

## Data and credits

OpenNGC (CC BY-SA 4.0), d3-celestial (BSD), astronomia (MIT), Astronomy Engine (MIT), WDS (USNO), 50MGC (Ohlson 2023), LVDB (Pace 2024), Baumgardt & Vasiliev 2021, Reid 2019, Antoja 2020, galstreams (BSD), HYG (CC BY-SA 4.0), Stellarium.

Moon and planet maps (resized, recoloured): NASA; Oleg Pluton (CC BY 4.0); Kexitt (CC BY 4.0); James Hastings-Trew; John van Vliet, RVS (CC BY-SA); Björn Jónsson. Font: IBM Plex (OFL).

© 2026 Sighwer
