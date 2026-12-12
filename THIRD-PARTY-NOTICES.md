# Сторонние компоненты и права

## Игра

**Werewolf: The Apocalypse — Heart of the Forest**

© Paradox Interactive, Werewolf: The Apocalypse® - Heart of the Forest™, 2020,
Paradox Interactive AB (publ) All rights reserved, published by Walkabout Games
Sp. z o.o. and developed by Different Tales z o.o. under license.

Этот репозиторий — неофициальная некоммерческая работа фанатов. Он не одобрен
и не аффилирован с Paradox Interactive, Walkabout Games и Different Tales.
Файлов игры здесь нет: только загрузчик, плагин, таблицы перевода и шрифты.
Для игры нужна легально приобретённая копия.

## BepInEx

В состав входит **BepInEx 5.4.23.3 x64** — загрузчик модов для Unity
(`BepInEx/core/`, `BepInEx/config/BepInEx.cfg`, `winhttp.dll`,
`doorstop_config.ini`). BepInEx распространяется по лицензии **LGPL-2.1**:

- https://github.com/BepInEx/BepInEx
- https://github.com/BepInEx/BepInEx/blob/master/LICENSE

Исходный код BepInEx доступен по ссылкам выше. `winhttp.dll` — это Unity
Doorstop из дистрибутива BepInEx, он тоже распространяется по LGPL-2.1.
Вместе с BepInEx поставляются его зависимости (HarmonyX, MonoMod, Mono.Cecil
и др.) на условиях их собственных лицензий; сведения о них есть в дистрибутиве
BepInEx.

## Плагин

`WerewolfRU.dll` и `WerewolfRU.MarkerFix.dll` — собственный код автора
перевода. Исходный код в этом репозитории не публикуется, отдельная лицензия
на код не установлена: плагин поставляется готовым для личного использования
с легально приобретённой копией игры.

## Шрифты

В `BepInEx/plugins/WerewolfRU/fonts/` лежат 29 файлов TTF. Лицензии указаны
по метаданным самих файлов:

| Шрифт | Файлов | Лицензия | Правообладатель |
|---|---|---|---|
| Cormorant Garamond | 9 | SIL OFL 1.1 | The Cormorant Project Authors |
| Correction Brush | 1 | SIL OFL 1.1 | GGBotNet |
| IBM Plex Mono | 1 | SIL OFL 1.1 | IBM Corp. |
| Merriweather | 4 | SIL OFL 1.1 | Sorkin Type Co |
| Pangolin | 1 | SIL OFL 1.1 | The Pangolin Project Authors |
| OpenDyslexic | 2 | SIL OFL 1.1 | Abbie Gonzalez |
| Open Sans | 6 | Apache 2.0 | Google Corporation |
| Open Sans Condensed | 4 | Apache 2.0 | Google Corporation |
| Funkrocker | 1 | только личное использование | Sharkshock Productions (Dennis Ludlow) |

У OpenDyslexic лицензия в метаданных файлов не записана; SIL OFL 1.1 указана
в репозитории проекта (opendyslexic.org).

Рядом со шрифтами лежат `OFL-CorrectionBrush.txt` и `Funkrocker-readme.txt`.
`Funkrocker-readme.txt` обязателен и должен оставаться рядом с `Funkrocker.ttf`:
шрифт бесплатен только для личного использования, для коммерческого нужно
соглашение с автором (www.sharkshock.net/license). Условия остальных лицензий
записаны в метаданных самих файлов шрифтов.

## Текст перевода

Русский текст перевода распространяется по лицензии **CC BY-NC-SA 4.0**.
Подробности и полный текст — в [LICENSE.txt](LICENSE.txt).
