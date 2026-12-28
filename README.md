# Запуск серверных компонентов Indeed CM с использованием пользовательских служб systemd

Продукт: Indeed CM

Затрагиваемые компоненты: Серверные компоненты Indeed CM

## Описание

Для запуска серверных компонентов Indeed CM настройте пользовательские службы systemd, работающие от имени локальной учетной записи.

## Создание локальной учетной записи

Выполните команду:
```
sudo adduser <имя пользователя>
```
Пример:
```
sudo adduser cmrunner
```

## Настройка пользовательского systemd

1. Включите механизм Linger для локальной учетной записи:
```
sudo loginctl enable-linger cmrunner
```
2. Переключитесь на локальную учетную запись:
```
su - cmrunner
```
3. Создайте каталог для пользовательских unit-файлов:
```
mkdir -p ~/.config/systemd/user
```
4. Завершите работу в оболочке локальной учетной записи:
```
exit
```

## Создание пользовательских unit-файлов

1. Переключитесь на локальную учетную запись:
```
su - cmrunner
```
2. Создайте файл:
```
nano create-cm-services.sh
```
3. Вставьте в файл следующий шаблон:
```
#!/bin/bash

for data in \
    "Indeed CM Management Console Application|mc|cm-mc|Cm.Web.ManagementConsole|5001" \
    "Indeed CM Self-Service Application|ss|cm-ss|Cm.Web.SelfService|5002" \
    "Indeed CM Remote Self-Service Application|rss|cm-rss|Cm.Web.RemoteSelfService|5003" \
    "Indeed CM Web API Application|api|cm-api|Cm.Web.API|5004" \
    "Indeed CM Credential Provider API Application|credprovapi|cm-credprovapi|Cm.Web.CredProv.API|5005" \
    "Indeed CM Agent Registration API Application|agentregistrationapi|cm-agentregistrationapi|Cm.Web.AgentRegistrationService.API|5006" \
    "Indeed CM Agent Service API Application|agentserviceapi|cm-agentserviceapi|Cm.Web.AgentService.API|5007" \
    "Indeed CM OIDC Application|oidc|cm-oidc|Cm.Oidc.Server|5008" \
    "Indeed CM Wizard Application|wizard|cm-wizard|Cm.Web.Wizard|5009"
do
    IFS='|' read -r desc dir cm exec port <<< "$data"
    cat > "$HOME/.config/systemd/user/$cm.service" <<EOF
[Unit]
Description=$desc

[Service]
WorkingDirectory=/opt/indeed/cm/$dir/
ExecStart=/opt/indeed/cm/$dir/$exec
Restart=always
RestartSec=10
KillSignal=SIGINT
SyslogIdentifier=$cm
Environment=ASPNETCORE_URLS="http://localhost:$port"
Environment=ASPNETCORE_ENVIRONMENT=Production
Environment=DOTNET_PRINT_TELEMETRY_MESSAGE=false

[Install]
WantedBy=default.target
EOF
done
```
4. Сохраните файл.
5. Назначьте права на выполнение bash-скрипта:
```
chmod +x create-cm-services.sh
```
6. Запустите bash-скрипт:
```
./create-cm-services.sh
```
7. Завершите работу в оболочке локальной учетной записи:
```
exit
```

## Отключение системных служб

В дистрибутиве Indeed CM перейдите в каталог ```IndeedCM.LinuxServer/Misc``` и запустите bash-срипт ```stop-cm-services.sh```:
```
sudo bash ./stop-cm-services.sh
```

## Настройка прав доступа

Для корректной работы серверных компонентов Indeed CM необходимо предоставить локальной учетной записи доступ к каталогам, содержащие ключи и файл PFX.

1. Скопируйте файл PFX в пользовательское хранилище сертификатов локальной учетной записи.
2. Назначьте локальную учетную запись владельцем файлов ключей и установите права доступа:
```
sudo chown cmrunner:cmrunner /etc/indeed/cm/keys/*.xml
sudo chmod 600 /etc/indeed/cm/keys/*.xml
```
3. Назначьте локальную учетную запись владельцем файла PFX и установите права доступа:
```
sudo chown cmrunner:cmrunner /home/cmrunner/.dotnet/corefx/cryptography/x509stores/my/PFXFILE.pfx
sudo chmod 600 /home/cmrunner/.dotnet/corefx/cryptography/x509stores/my/PFXFILE.pfx
```

## Запуск пользовательских служб

Войдите в сеанс под локальной учетной записью ```cmrunner```.

1. Выполните перезагрузку конфигурации пользовательского systemd:
```
systemctl --user daemon-reload
```
2. Включите все пользовательские службы Indeed CM в автозапуск:
```
systemctl --user enable cm-mc cm-ss cm-rss cm-api cm-credprovapi cm-agentregistrationapi cm-agentserviceapi cm-oidc
```
3. Запустите пользовательские службы Indeed CM:
```
systemctl --user start cm-mc cm-ss cm-rss cm-api cm-credprovapi cm-agentregistrationapi cm-agentserviceapi cm-oidc
```
