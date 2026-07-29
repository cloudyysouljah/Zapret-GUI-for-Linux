# Профили nfqws для Linux

Каталог `profiles` содержит Linux-версии всех стратегических профилей
`core/general*.bat`. Параметры стратегий сохранены, а специфичные для WinDivert
параметры `--wf-tcp` и `--wf-udp` заменены правилами NFQUEUE в `nftables`.

## Требования

- Linux с `nftables`, `iproute2` и поддержкой `NFQUEUE` в ядре;
- собранный Linux-бинарник `nfqws`;
- права root для управления NFQUEUE и `nftables`.

Положите `nfqws` в `core/linux/bin/nfqws`, установите его системно или передайте
путь через `NFQWS_BIN`.

Пример запуска:

```bash
sudo NFQWS_BIN=/opt/zapret/nfq/nfqws \
  ./core/linux/profiles/general.sh
```

Остановка:

```bash
sudo ./core/linux/stop.sh
```

## Настройки окружения

- `ZAPRET_INTERFACE` — WAN-интерфейс; по умолчанию определяется через IPv4-маршрут;
- `ZAPRET_QUEUE_NUM` — номер NFQUEUE, по умолчанию `200`;
- `ZAPRET_NFT_TABLE` — имя временной таблицы, по умолчанию `zapret_gui`;
- `NFQWS_BIN` — полный путь к `nfqws`;
- `ZAPRET_NFQWS_UID` — UID:GID, до которых `nfqws` сбрасывает root; по умолчанию
  используются владелец и группа каталога `core`;
- `GAME_FILTER_TCP` и `GAME_FILTER_UDP` — игровые порты, по умолчанию `12`;
- `ZAPRET_TCP_PACKET_RANGE` и `ZAPRET_UDP_PACKET_RANGE` — диапазон первых
  пакетов conntrack, отправляемых в очередь, по умолчанию `1-12`;
- `ZAPRET_REPLY_PACKET_RANGE` — диапазон ответных TCP-пакетов, по умолчанию `1-3`.

Для игрового режима, аналогичного Windows-настройке `all`, используйте:

```bash
sudo GAME_FILTER_TCP=1024-65535 GAME_FILTER_UDP=1024-65535 \
  ./core/linux/profiles/general.sh
```

Профили рассчитаны на локальный компьютер: правила ставятся в цепочки
`postrouting` и `prerouting` выбранного WAN-интерфейса. При завершении процесса
созданная таблица `nftables` удаляется.

## Повторная генерация

После изменения Windows-профилей Linux-версии можно обновить командой:

```bash
python3 scripts/convert_profiles_to_nfqws.py
```
