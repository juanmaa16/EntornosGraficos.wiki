Una vez clonado el repositorio:

**1- Instalar las dependencias:**

Es necesario tener instalado [composer](https://getcomposer.org/), luego dirigirse al directorio **web** y si existe el archivo *composer.lock* **eliminarlo**. Desde la consola, dirigirse a la ruta donde está clonado el repositorio, y dentro de la carpeta raiz ejecutar el siguiente comando:
```
composer install
```

**2 - Generar una Application Key:**

Desde la consola ejecutar el siguiente comando
```
php artisan key:generate
```
*Más información: http://laravel-recipes.com/recipes/283/generating-a-new-application-key*
Guardar la key generada para luego pegarla en el archivo de configuración.

**3- Crear el archivo de configuración:**

Se deberá crear el [archivo de configuración del entorno](https://laravel.com/docs/master/configuration#environment-configuration) en el que se está trabajando. El archivo deberá ser nombrado *.env*, por defecto viene un ejemplo del mismo en el directorio raiz: [.env.example](https://github.com/juanmaa16/EntornosGraficos/blob/master/.env.example), entonces, se deberá copiar, pegar y renombrar dicho archivo a *.env* únicamente.
Este archivo contiene la información del entorno en el que se está trabajando, en este caso local.

Un ejemplo para éste proyecto: 
```.env
APP_ENV=local
APP_DEBUG=true
APP_KEY=hUMrVYvvYkUsMovNhgQU0oBYzbTCxFXU

DB_HOST=127.0.0.1
DB_DATABASE=entornos_db
DB_USERNAME=entornos
DB_PASSWORD=entornospassword

CACHE_DRIVER=file
SESSION_DRIVER=file
QUEUE_DRIVER=sync

MAIL_DRIVER=smtp
MAIL_HOST=mailtrap.io
MAIL_PORT=2525
MAIL_USERNAME=null
MAIL_PASSWORD=null
MAIL_ENCRYPTION=null
```

*Recomendación: en DB_HOST poner **127.0.0.1**, poniendo **localhost** hay comandos para actualizar la db que no me funcionan (desconozco el motivo).*