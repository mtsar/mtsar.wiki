1. `git clone https://github.com/dustalov/mtsar.git mtsar && cd mtsar`
2. `cp -f environment.sample.yml environment.yml` then customize it
3. `docker build -t mtsar .`
4. `docker-compose up -d postgres` and ensure that the PostgreSQL has been started
5. `docker-compose run --rm app java -jar mtsar.jar db migrate environment.yml` for the first time
6. `docker-compose up --no-recreate -d app`