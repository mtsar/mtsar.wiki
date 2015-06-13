Quite obvious.

<http://mtsar.herokuapp.com/>

`heroku addons:create heroku-postgresql:hobby-dev`

```yaml
server:
    type: simple
    applicationContextPath: /
    connector:
        type: http
        port: 8080
```

`-Ddw.server.connector.port=$PORT`

`heroku.yml`