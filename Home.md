Running PHPCS directly from docker container

```
docker run -it --rm --volume "$PWD":/app wpunit/php:wpcs phpcs --standard=/app/phpcs.xml /app
```