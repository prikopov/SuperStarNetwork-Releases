# SuperStarNetwork

[Скачать последнюю версию](https://github.com/prikopov/SuperStarNetwork-Releases/releases/latest) · [Личный кабинет](https://app.network.rip)

Для сборок с изменённым Xray в Releases также есть `xray-source.patch` (MPL-2.0). Патч применяется к [исходному Xray 26.11.9](https://github.com/XTLS/Xray-core/tree/676eaf66f8f05d4d558ee7a74b4736623d3feeb9) командой `git apply xray-source.patch`. Соберите `./main` на Go 1.27.0.

Актуальный релиз содержит установщик Windows x64, APK для Android ARM64 и x86_64, а также экспериментальные пакеты Linux x86_64 и образы macOS 15+ для Apple Silicon и Intel. Версия каждой сборки указана в имени файла.

Для автоматического обновления Windows тот же релиз содержит подписанные метаданные `latest.json`. При очередной публикации Windows сборки остальных платформ переносятся из текущего актуального релиза.
