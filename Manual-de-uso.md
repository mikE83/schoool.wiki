Este es el manual de uso de rest api School

Prueba PAGO FACIL

Descripción Técnica
Lenguaje de programación: PHP versión 7
Framework de desarrollo: Laravel versión 5.5
Base de Datos: Postgres *
Versionador: GIT
*Se implemento mediante migraciones por lo cual solo se debe cambiar la configuración para implementarlo en mysql 



Cambiar por mysql y configurar los parámetros de la siguiente imagen.






Instalación
Requerimientos
	PHP, composer, postgresql o mysql, GIT

1.	Descomprimir el archivo schools.tar.gz en el directorio de su preferencia
2.	Ingresar a la carpeta school
3.	Dar el siguiente comando composer install
4.	Php artisan migrate
5.	Php db:seed (carga en bd de registros para probar la herramienta).
6.	php artisan serve –host= TUIP

API REST
Configuración de rutas
/var/www/html/school/routes.php



Modelos
/var/www/html/school/app
Student Modelo que se encarga de integrarse con con la tabla t_alumnos 
Courses Modelo que se encarga con integrarse con la tabla t_materias
Califcations Modelo que se encarga con integrarse con la tabla t_calificaciones


Controladores
school/app/Http/Controllers
StudentController.php Controlador que se encarga de realizar y resolver las peticiones de la prueba

