1.Abrimos la consola y nos ubicamos en nuestro proyecto RegistroAsistencias/server5,luego colocamos

            php artisan migrate:install

2. Creamos la tabla
            
           php artisan make:migration create_Attendance --create=Attendance

3. Nos dirigimos al proyecto RegistroAsistencias, nos ubicamos en la tabla creada y le agregamos los campos que contendra esta tabla
           
           $table->increments('Id')->unsigned();
           $table->string('StudentId',10);
    	   $table->string('CourseId',15);
           $table->integer('Attendance')->unsigned();
	   $table->timestamps(); 
           

4. volvemos a la consola y colocamos
            
            php artisan migrate

