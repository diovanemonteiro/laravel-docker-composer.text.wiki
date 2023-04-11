Welcome to the laravel-docker-composer.text wiki!

### Docker Cheatsheet
```shell
docker run -it --rm -u $UID:$UID -v $(pwd):/app composer:2.5 composer create-project laravel/laravel .

docker run -it --rm -v $(pwd):/var/www composer:2.5 composer install

docker exec laravel-composertest-app-1 php artisan make:model Comment

docker run --rm \
    -u "$(id -u):$(id -g)" \
    -v "$(pwd):/var/www/html" \
    -w /var/www/html \
    composer:2.5 \
    composer create laravel/laravel . --ignore-platform-reqs
```

```shell
docker container run -d -p 8080:3000 -v $(pwd):/var/www -w /var/www node /bin/bash -c "npm install && npm start"
```