There are many deployment options for Mechanical Tsar making to possible to start the annotation process in a few minutes. This page contains only the most generic or popular.

## systemd

It is necessary to build Mechanical Tsar before proceeding to the deployment (see [[Building]]). Assuming that the software has been compiled successfully, select a directory like `/srv/mtsar` in which deployment will be done.

### Environment Variables

Write environment variables to the `/srv/mtsar/environment` file.

```ini
JVM_OPTIONS=-Xms512m -Xmx512m
```

### System Configuration

Configure Mechanical Tsar and store the resulting YAML configuration as `/srv/mtsar/environment.yml` (see [[Building]] for details).

### Service File

Create a systemd service file `/etc/systemd/system/mtsar.service`.

```ini
[Unit]
Description=Mechanical Tsar
After=local-fs.target network.target

[Service]
User=mtsar
EnvironmentFile=/srv/mtsar/environment
WorkingDirectory=/srv/mtsar
ExecStart=/usr/java/default/bin/java -jar -server $JVM_OPTIONS mtsar.jar server /srv/mtsar/environment.yml
Restart=always

[Install]
WantedBy=multi-user.target
```

### First Time Setup

Run database migrations using `/usr/java/default/bin/java -jar mtsar.jar db migrate /srv/mtsar/mtsar.yml`.

Create a special user for Mechanical Tsar (`sudo useradd mtsar`) and change the ownership of the `/srv/mtsar` content: `sudo chown -R mtsar:mtsar /srv/mtsar`.

### Running

Finally, enable (`sudo systemctl enable mtsar`) and start (`sudo systemctl start mtsar`) Mechanical Tsar.

## Docker

1. `git clone git@github.com:dustalov/mtsar.git mtsar && cd mtsar`
2. `cp -f environment.sample.yml environment.yml` then customize it
3. `docker build -t mtsar .`
4. `docker-compose up -d postgres` and ensure that the PostgreSQL has been started
5. `docker-compose run --rm app java -jar mtsar.jar db migrate development.yml` for the first time
6. `docker-compose up --no-recreate -d app`

## Heroku