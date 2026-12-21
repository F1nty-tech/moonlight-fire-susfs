[README.md](https://github.com/user-attachments/files/36642736/README.md)
# MoonLight Kernel — fire + KernelSU-Next + SuSFS

Кастомная сборка ядра для Xiaomi Redmi Note 10S / M2101K7AG (codename: fire, SoC MTK G95)
на базе [MoonLightKernel_xiaomi_heat_fire](ссылка на апстрим) (Linux 4.19.325-cip134).

## Что внутри

- **KernelSU-Next v3.2.0-legacy** (rifsxd, ветка legacy) — вендорен в `drivers/kernelsu/`,
  manual hook (execve, faccessat, stat, reboot). Kprobe-хук не используется.
- **SuSFS v1.5.7** — ядерная часть в `fs/susfs.c`, заголовки в `include/linux/`.
  Интеграция в `fs/namespace.c`, `fs/exec.c`, `fs/namei.c`, `fs/open.c`, `kernel/sched/`.
- Дефолтный конфиг — `arch/arm64/configs/fire_defconfig`, блок KSU/SuSFS в конце.
  `CONFIG_KSU_SUSFS_SUS_SU` выключен (non-GKI), `CONFIG_TMPFS_XATTR=y`.
- Полный дифф против чистого main лежит в `overlay/` (27 файлов) и дублируется
  патчем `susfs_integration.patch`.
- Основной ветке соответствует [ветка мейнтейнера new-rebase-KSUN] — там же взят
  референс для разрешения конфликтов susfs-патча (4 файла слиты вручную).

⚠ В стоковом дереве main лежит файл `arch/arm64/configs/ksu_defconfig` — это
шаблон конфига без кода KSU, kbuild его игнорирует. Не путать с реальной интеграцией.

## Сборка

GitHub Actions: `.github/workflows/build.yml`
— checkout дерева → накат overlay + drivers_kernelsu.tar.gz →
→ clang r383902b → `./build.sh fire` → упаковка AnyKernel3.

Артефакт после прогона: `AnyKernel3-*.zip` в Actions → Artifacts.

## Прошивка

1. Обязательно сделать бэкап `boot` и `dtbo` (fastboot / TWRP / дамп разделов).
2. Прошить `AnyKernel3-*.zip` через recovery или fastboot.
3. Менеджер: **KernelSU-Next** (`com.rifsxd.ksunext`) — ванильный
   me.weishu.kernelsu с этим ядром работать НЕ будет.
4. Проверка после загрузки: `su`, затем `dmesg | grep -iE "susfs|kernelsu"`.

## Поддержка панелей LCM

В defconfig включены все четыре панели (0a/0b/0c/0d). Тестировалось мейнтейнером
на 0d; 0a/0b/0c — конфигурационно совместимы, первое включение — аккуратно.

## Известные ограничения

- SUS_SU выключен: non-GKI 4.19 его не поддерживает, скрытие через sus_mount/umount.
- Первый свой билд не проверен на устройстве — не прошивать без бэкапа.

## Кредиты

- MoonLight (мейнтейнер дерева и сборки) — ядро, build.sh, AnyKernel-пакет.
- [rifsxd/KernelSU-Next](https://github.com/rifsxd/KernelSU-Next) — рут.
- [kernel-toast/susfs4k] (и ветка VicTim по susfs 1.5.7+) — SuSFS.
- osm0sis — AnyKernel3.
