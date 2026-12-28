# SuperStarNetwork

[Скачать последнюю версию](https://github.com/prikopov/SuperStarNetwork-Releases/releases/latest) · [Личный кабинет](https://app.network.rip)

Для сборок с изменённым Xray в Releases также есть `xray-source.patch` (MPL-2.0). Патч применяется к [исходному Xray 26.11.9](https://github.com/XTLS/Xray-core/tree/676eaf66f8f05d4d558ee7a74b4736623d3feeb9) командой `git apply xray-source.patch`. Соберите `./main` на Go 1.27.0.

## Как выбрать установщик

| Платформа | Файл |
| --- | --- |
| Windows x64 | `x64-setup.exe` |
| Android и Android TV, ARM64 | `arm64.apk` |
| Android и Android TV, x86_64 | `x86_64.apk` |
| Ubuntu 24.04 x64 | `.deb` |
| Arch Linux x86_64 | `.pkg.tar.zst` |
| Linux x86_64 с установленной службой TUN | `.AppImage` |
| macOS 15+ на Apple Silicon | `macOS-arm64.pkg` |
| macOS 15+ на Intel | `macOS-amd64.pkg` |

Сборки для Linux и macOS экспериментальные. Для первого запуска TUN в Linux установите пакет для своего дистрибутива. В macOS установщик добавляет службу TUN вместе с приложением.

Клиент Windows проверяет обновления по `latest.json` и сверяет подпись установщика. Файлы `.sig` и `latest.json` вручную скачивать не требуется.

С версии 0.2.15 клиенты Linux, macOS, Android и Android TV проверяют обновления при запуске и каждые шесть часов работы. В разделе «О приложении» можно проверить версию вручную и скачать пакет для своего устройства. Установите скачанный пакет самостоятельно. На телевизоре можно отсканировать QR-код телефоном и перенести APK на телевизор.
