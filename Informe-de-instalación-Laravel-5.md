## Resumen
1. Servidor con Ubuntu 14.0.4.01
2. Instalación de LAMP

## Instalación de LAMP
Para instalar Apache, MySQL y PHP se corre el siguiente comando desde la terminal:
`$ sudo apt-get install apache2  mysql-server php5-mysql php5 libapache2-mod-php5 php5-mcrypt git`
Esto instala los paquetes necesarios en nuestro sistema. Luego de esto contamos con Apache2, MySQL y PHP5.
Clonamos el repositorio de GitHub donde se montaran los cambios al proyecto:
`git clone git@github.com:dansimancas/RegistroAsistencias.git`
Nos movemos a la carpeta del proyecto y dentro de esta a la carpeta del server5
`Cd /RegistroAsistencias/server5`
Luego, descargamos en esta ubicación Composer
`curl -sS https://getcomposer.org/installer | php`
Movemos composer (exe) al path del sistema
`sudo mv composer.phar /usr/bin/composer`