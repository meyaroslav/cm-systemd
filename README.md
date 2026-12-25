# Запуск служб Indeed CM с использованием пользовательского systemd

Продукт: Indeed CM

Затрагиваемые компоненты: серверные компоненты Indeed CM

## Описание

Для запуска серверных компонентов Indeed CM используйте пользовательские службы systemd под доменной учетной записью LDAP.

## Настройка пользовательского systemd

1. Включите механизм Linger для доменной учетной записи:
```
sudo loginctl enable-linger servicecm
```
2. Создайте каталог для пользовательских unit-файлов:
```
sudo -u servicecm mkdir -p /home/INDEED/servicecm/.config/systemd/user
```
## Создание пользовательских unit-файлов:

1. Переключитесь на доменную учетную запись:
```
sudo -u servicecm -H bash
```
2. Создайте unit-файлы для серверных компонентов Indeed CM:
```
for item in \
"cm-agentregistrationapi agentregistrationapi Cm.Web.AgentRegistrationService.API 5006" \
"cm-agentserviceapi agentserviceapi Cm.Web.AgentService.API 5007" \
"cm-api api Cm.Web.API 5004" \
"cm-credprovapi credprovapi Cm.Web.CredProv.API 5005" \
"cm-mc mc Cm.Web.ManagementConsole 5001" \
"cm-oidc oidc Cm.Oidc.Server 5008" \
"cm-rss rss Cm.Web.RemoteSelfService 5003" \
"cm-ss ss Cm.Web.SelfService 5002" \
"cm-wizard wizard Cm.Web.Wizard 5009"
do
read -r name dir exec port <<< "$item"
cat > "/home/INDEED/servicecm/.config/systemd/user/$name.service" <<EOF
[Unit]
Description=Indeed CM $name
After=network.target

[Service]
WorkingDirectory=/opt/indeed/cm/$dir
ExecStart=/opt/indeed/cm/$dir/$exec
Restart=always
RestartSec=10
KillSignal=SIGINT
Environment=ASPNETCORE_URLS=http://localhost:$port
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=DOTNET_PRINT_TELEMETRY_MESSAGE=false

[Install]
WantedBy=default.target
EOF
done
```
3. Завершите работу в оболочке доменной учетной записи:
```
exit
```

## Настройка прав доступа

Предоставьте доменной учетной записи права на запись в каталоги и файлы, необходимые для работы компонентов Indeed CM.

## Отключение системных служб

Отключите системные службы Indeed CM:
```
sudo systemctl disable --now \
cm-agentregistrationapi \
cm-agentserviceapi \
cm-api \
cm-credprovapi \
cm-mc \
cm-oidc \
cm-rss \
cm-ss \
cm-wizard
```

## Загрузка конфигурации и запуск пользовательских служб

1. Получите UID доменной учетной записи:
```
id -u servicecm
```
2. Выполните перезагрузку конфигурации пользовательского systemd:
```
sudo -u servicecm env \
XDG_RUNTIME_DIR=/run/user/<UID доменной учетной записи> \
DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/<UID доменной учетной записи>/bus \
systemctl --user daemon-reload
```
3. Включите все пользовательские службы в автозапуск:
```
sudo -u servicecm env \
XDG_RUNTIME_DIR=/run/user/<UID доменной учетной записи> \
DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/<UID доменной учетной записи>/bus \
systemctl --user enable \
cm-agentregistrationapi cm-agentserviceapi cm-api \
cm-credprovapi cm-mc cm-oidc cm-rss cm-ss cm-wizard
```
4. Запустите службы:
```
sudo -u servicecm env \
XDG_RUNTIME_DIR=/run/user/<UID доменной учетной записи> \
DBUS_SESSION_BUS_ADDRESS=unix:path=/run/user/<UID доменной учетной записи>/bus \
systemctl --user start \
cm-agentregistrationapi cm-agentserviceapi cm-api \
cm-credprovapi cm-mc cm-oidc cm-rss cm-ss cm-wizard
```
