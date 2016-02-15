Primero, crear la base de datos con el script.



**Migrations**

Para crear nuevas tablas se deberán crear archivos [Migrations](https://laravel.com/docs/master/migrations)

Existe un comando para ejecutar las migraciones, el que deberemos usar cuando se clona el repositorio, y cada vez que lo sincronicemos para verificar si hay nuevas tablas y que las mismas se creen automáticamente:
```
php artisan migrate
```

Documentación completa: https://laravel.com/docs/master/migrations#running-migrations


**Seeders**

Para llenar las tablas con valores de prueba se utilizar los archivos [Seeders](https://laravel.com/docs/master/seeding)

Al igual que las migraciones, existe un comando para ejecutar todos los archivos Seeds juntos, si existen tablas que aún no fueron llenadas con los valores de prueba se hará automáticamente

```
php artisan db:seed
```

Documentación completa: https://laravel.com/docs/master/seeding