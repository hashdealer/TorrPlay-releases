# Сторонние компоненты

TorrPlay поставляется вместе со следующими программами и библиотеками без изменений в их коде.

| Компонент | Версия | Лицензия | Исходный код |
|---|---|---|---|
| TorrServer (отдельная программа, запускается TorrPlay) | MatriX.152 | GPL-3.0 | <https://github.com/YouROK/TorrServer/tree/MatriX.152> |
| libmpv (mpv) | 0.36.0 | LGPL-2.1-or-later | <https://github.com/media-kit/libmpv-darwin-build/tree/v0.7.3> |
| FFmpeg (libavcodec, libavformat, libavfilter, libavutil, libswresample, libswscale) | 6.0, собран с `--enable-version3` без `--enable-gpl` | LGPL-3.0-or-later | там же |
| libass | из сборки media-kit v0.7.3 | ISC | там же |
| dav1d | там же | BSD-2-Clause | там же |
| FreeType | там же | FreeType License (FTL) | там же |
| FriBidi | там же | LGPL-2.1-or-later | там же |
| HarfBuzz | там же | MIT («Old MIT») | там же |
| Mbed TLS | там же | Apache-2.0 | там же |
| libpng | там же | libpng License | там же |
| uchardet | там же | MPL-1.1 / GPL-2.0+ / LGPL-2.1+ | там же |
| libxml2 | там же | MIT | там же |

Сборка media-kit/libmpv-darwin-build v0.7.3 (вариант `video-default`) содержит рецепты и ссылки на исходники всех библиотек из таблицы. Библиотеки подключаются динамически и лежат в `TorrPlay.app/Contents/Frameworks`: их можно заменить своими сборками.

Тексты лицензий GNU — в папке [licenses](licenses/): [GPL-3.0](licenses/gpl-3.0.txt), [LGPL-2.1](licenses/lgpl-2.1.txt), [LGPL-3.0](licenses/lgpl-3.0.txt).

Описания и постеры фильмов загружаются из TMDB, если пользователь укажет свой ключ API. TorrPlay использует TMDB API, но не одобрен и не сертифицирован TMDB.
