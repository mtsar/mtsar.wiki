There are many deployment options for Mechanical Tsar making to possible to start the annotation process in a few minutes. This page contains only the most generic or popular.

## systemd

It is necessary to build Mechanical Tsar before proceeding to the deployment (see [[Building]]). Assuming that the software has been compiled successfully, select a directory like `/srv/mtsar` in which deployment will be done.

Firstly, write environment variables to the `/srv/mtsar/environment` file.

```ini
JVM_OPTIONS=-Xms512m -Xmx512m
```

Secondly, configure Mechanical Tsar and store the resulting YAML configuration as `/srv/mtsar/mtsar.yml` (see [[Building]] for details).

Thirdly, create a systemd service file `/etc/systemd/system/mtsar.service`.

```ini
[Unit]
Description=Mechanical Tsar
After=local-fs.target network.target

[Service]
User=mtsar
EnvironmentFile=/srv/mtsar/environment
WorkingDirectory=/srv/mtsar
ExecStart=/usr/java/default/bin/java -jar -server $JVM_OPTIONS mtsar.jar server /srv/mtsar/mtsar.yml
Restart=always

[Install]
WantedBy=multi-user.target
```

Fourthly, run database migrations using `/usr/java/default/bin/java -jar mtsar.jar db migrate /srv/mtsar/mtsar.yml`. This should be done only once at first time setup.

Finally, enable (`sudo systemctl enable mtsar`) and start (`sudo systemctl start mtsar`) Mechanical Tsar.

## Docker

## Heroku