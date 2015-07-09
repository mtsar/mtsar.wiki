## Official Docker Image

```
docker run -v /path/to/log:/var/log/mtsar \
  -e POSTGRES_PORT_5432_TCP_ADDR=192.168.1.2 \
  -p 8080:8080 -p 8081:8081 --restart=always --name=mtsar \
  -d nlpub/mtsar
```

## Custom-Built Docker Image

* `git clone https://github.com/dustalov/mtsar.git mtsar && cd mtsar`
* `docker build -t mtsar .`

```
docker run -v /path/to/log:/var/log/mtsar \
  -e POSTGRES_PORT_5432_TCP_ADDR=192.168.1.2 \
  -p 8080:8080 -p 8081:8081 --restart=always --name=mtsar \
  -d mtsar
```

## Custom-Built Image with Docker Compose

1. `git clone https://github.com/dustalov/mtsar.git mtsar && cd mtsar`
3. `docker build -t mtsar .`
4. `docker-compose up -d postgres` and ensure that the PostgreSQL has been started
5. `docker-compose run --rm app /mtsar/mtsar.sh db migrate` for the first time
6. `docker-compose up --no-recreate -d app`