# home-vpn-redshield

Общий VPN-контейнер Gluetun для приложений на домашнем Ubuntu Server.
Он подключается к Red Shield по WireGuard. Приложения могут использовать
его сеть из своих Compose-проектов. SSH самого сервера идёт через обычную сеть.

## Восстановление на новом сервере

1. Установи Docker Engine и Docker Compose. В Ubuntu 26.04 пакеты
   `docker.io` и `docker-compose-v2` доступны в репозитории Ubuntu.
2. Клонируй этот репозиторий. Скачай отдельный профиль WireGuard в личном
   кабинете Red Shield или восстанови профиль из защищённой резервной копии.
3. Помести профиль в `secrets/wg0.conf` и дай доступ только владельцу.
   Переменная `REDSHIELD_WIREGUARD_CONFIG` позволяет указать абсолютный путь
   к файлу в другом месте. Профиль содержит приватный ключ и хранится вне Git.
   Если в строке `Endpoint` указано имя, узнай его IPv4 командой
   `getent ahostsv4 имя` на сервере и замени в рабочей копии только имя на IP,
   оставив порт. Gluetun ожидает IP в этом поле. Сохрани исходный профиль
   для повторной настройки, если адрес провайдера изменится.
   В рабочей копии оставь в строке `Address` только IPv4 с маской.
   На текущем сервере Gluetun отклоняет IPv6-адрес этого профиля.

```bash
install -d -m 700 secrets
install -m 600 /путь/к/профилю.conf secrets/wg0.conf
sudo docker compose config -q
sudo docker compose up -d --wait --wait-timeout 90
sudo docker compose ps
```

Контейнер должен быть `healthy`. При штатной перезагрузке Docker восстановит
работавший контейнер по политике `unless-stopped`. При сбое посмотри последние
сообщения Gluetun командой `sudo docker compose logs --tail=80 gluetun`.

## Проверка трафика

Сравни адрес сервера и адрес запроса из сети VPN. Команды обращаются к
публичному сервису проверки IP и выводят адрес только локально.

```bash
curl -4fsS --max-time 10 https://api.ipify.org && printf '\n'
sudo docker compose exec -T gluetun wget -qO- -T 10 https://api.ipify.org && printf '\n'
```

Адреса должны различаться. Дополнительно проверь нужный приложению API из
контейнера, подключённого к `home-vpn`.

## Подключение приложений

В Compose-файле приложения добавь к его сервису:

```yaml
network_mode: "container:home-vpn"
```

Сначала подними `home-vpn` и дождись готовности туннеля, затем запусти приложение.
При пересоздании контейнера `home-vpn` пересоздай и подключённые контейнеры.
Они используют общие сетевые интерфейсы и порты.

[Red Shield WireGuard](https://redshieldvpn.com/en/help/vpn_on_linux/wireguard_linux_cli) ·
[Подключение контейнеров к Gluetun](https://github.com/qdm12/gluetun-wiki/blob/main/setup/connect-a-container-to-gluetun.md)
