# Linux

Linux поддерживается начиная с версии 3.1. Используется движок `nfqws2` поверх
nftables (iptables как fallback) и NFQUEUE. Интерфейс работает от пользователя,
а привилегированные операции выполняет отдельный helper через polkit.

## Требования

- x86_64.
- `nftables` (рекомендуется) или iptables.
- `polkit` с `pkexec` и агентом аутентификации в графической сессии.
- Ядро с поддержкой NFQUEUE и модулем `nfnetlink_queue` (обычно загружается
  автоматически).
- Для сборки из исходников: Python 3.11+, Rust 1.85+, dev-пакеты netfilter.

## Установка

### Одной командой

Для стабильных релизов, начиная с 3.1:

```bash
curl -fsSL https://github.com/peshk0v/Zapret-Zen/releases/latest/download/install.sh | bash
```

Скрипт определяет дистрибутив и архитектуру, выбирает `.deb`, `.rpm` или
tar.gz, проверяет `SHA256SUMS.txt` и устанавливает helper, polkit-файлы и
desktop-запись. Один запрос пароля нужен для системной установки.

Удаление:

```bash
curl -fsSL https://github.com/peshk0v/Zapret-Zen/releases/latest/download/install.sh | bash -s -- --uninstall
```

Флаг `--purge` дополнительно удаляет профиль `~/.zapret-zen`.

### Пакеты

```bash
# Debian / Ubuntu
sudo apt install ./zapret-zen-v<version>-linux-x86_64.deb

# Fedora / RHEL
sudo dnf install ./zapret-zen-v<version>-linux-x86_64.rpm

# Портативный архив
tar -xzf zapret-zen-v<version>-linux-x86_64.tar.gz
./zapret-zen-<version>-linux-x86_64/zapret-zen
```

### Arch Linux

```bash
yay -S zapret-zen-bin
```

Для beta-канала используется `zapret-zen-beta-bin`; порядок установки описан в
[Базе для разработки](База-для-разработки).

## Первый запуск и права

Интерфейс никогда не запускается от root. Единственная привилегированная
точка — `zapret-zen-privileged serve-privileged`, запускаемая через `pkexec`.
Она:

- открывает Unix-сокет с правами `0600`;
- проверяет `SO_PEERCRED` на каждом запросе;
- применяет nftables-правила, запускает `nfqws2` в отдельной группе процессов,
  пишет `/etc/hosts` и раскладывает runtime в `/var/cache/zapret-zen`.

Helper переживает закрытие интерфейса, поэтому следующий запуск не требует
пароля снова. Бездействующий процесс завершается по таймауту (по умолчанию два
часа, переменная `ZAPRET_ZEN_PRIV_IDLE_TIMEOUT`). Если процесс-инициатор исчез,
helper останавливает движок и снимает nftables-правила.

Пакет устанавливает два файла polkit:

- `org.zapretzen.policy` — обычная аутентификация;
- `49-zapret-zen.rules` — беспарольный запуск установленного helper для групп
  `wheel` (Arch, Fedora) и `sudo` (Debian, Ubuntu). Эти пользователи и так
  могут получить root; остальные проходят аутентификацию.

Пароль нигде не сохраняется. `setcap` на `nfqws2` не используется: helper нужен
root не только для захвата пакетов, но и для `/etc/hosts`, `sysctl`, `modprobe`
и staging в `/var/cache/zapret-zen`. Кроме того, capabilities сбрасываются при
замене бинарника обновлением.

## Автозапуск и трей

Автозапуск создаёт XDG-файл `~/.config/autostart/zapret-zen.desktop` с
параметром `--autostart-launch`. Приложение запускается от пользователя, без
root. В трее доступны открытие окна, переключение компонентов и выход.

Если в сессии нет tray host (некоторые Wayland-композиторы и минимальные WM),
окно не скрывается в трей: приложение закрывается, чтобы не оставить
недоступный процесс.

## Данные и логи

- Профиль, настройки, моды и логи: `~/.zapret-zen`.
- Системный кэш: `/var/cache/zapret-zen`.
- Установленные файлы: `/usr/lib/zapret-zen` (пакет) или `/opt/zapret-zen`
  (tar.gz).
- Логи: `~/.zapret-zen/logs`.

## Отличия от Windows

- Движок `nfqws2`, а не `winws2`; WinDivert не используется.
- Вместо Windows Firewall для QUIC применяется nftables-таблица
  `zapret_zen_quic`.
- Нет менеджера DNS и профиля YouTube WS; для YouTube используется отдельная
  стратегия.
- Самообновление AUR-пакета отключено: обновляйте через `yay` или `paru`.
- Автозапуск через XDG, а не через планировщик задач.

## Диагностика

Проверить nftables и процессы:

```bash
sudo nft list table inet zapret_zen
pgrep -a nfqws2
ps -ef | grep -E 'zapret-zen|nfqws2' | grep -v grep
```

Проверить polkit и helper:

```bash
pkaction --action-id org.freedesktop.policykit.exec --verbose
ls -l /usr/libexec/zapret-zen/zapret-zen-privileged
```

Типовые ошибки:

- `nft: command not found` — установите `nftables`.
- Нет окна аутентификации — в сессии не запущен polkit-агент.
- Движок не стартует — смотрите `~/.zapret-zen/logs` и вывод
  `journalctl --user -n 100`.
- Пароль спрашивается каждый раз — проверьте, что установлен
  `49-zapret-zen.rules`, а пользователь входит в `wheel` или `sudo`.

## Удаление

```bash
curl -fsSL https://github.com/peshk0v/Zapret-Zen/releases/latest/download/install.sh | bash -s -- --uninstall
```

Для AUR:

```bash
yay -Rns zapret-zen-bin
```

Профиль `~/.zapret-zen` сохраняется, если не указан `--purge`.

## См. также

- [Linux-движок nfqws2](Linux-движок-nfqws2) — nftables/iptables, nfqws2, права и кэш
- [Возможности и совместимость](Возможности-и-совместимость)
- [База для разработки](База-для-разработки)
- [Частые проблемы](Частые-проблемы)
