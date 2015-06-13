Make sure that the following dependencies are installed:

* Linux,
* PostgreSQL ≥ 9.3,
* JDK 8,
* Apache Maven.

## Setup

1. `git clone git@github.com:dustalov/mtsar.git mtsar && cd mtsar`
2. `cp -f environment.sample.yml environment.yml` then customize it
3. `mvn package` builds `target/mtsar-XXX.jar`
4. `java -jar target/mtsar-XXX.jar db migrate environment.yml`

## Running

* `java -jar target/mtsar-XXX.jar server environment.yml`

## Deploying

There are many deployment options for Mechanical Tsar making to possible to start the annotation process in a few minutes. Consider such options as [[systemd|Running on systemd]], [[Docker|Running on Docker]] or [[Heroku|Running on Heroku]].