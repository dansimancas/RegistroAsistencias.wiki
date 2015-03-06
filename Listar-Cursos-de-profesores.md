## Modelos
Crear modelo SiriusCourseModel
Escribir en la terminal en el directorio RegistroAsistencias/server5

`php artisan make:model SiriusCourseModel`

Dentro del modelo:

`protected $table = 'SIRIUS_COURSES';`

Crear modelo SiriusStudentModel
Escribir en la terminal en el directorio RegistroAsistencias/server5

`php artisan make:model SiriusStudentModel`

`protected $table = 'SIRIUS_STUDENTS';`

## Controladores
Crear modelo ListarCursos
Escribir en la terminal en el directorio RegistroAsistencias/server5

`php artisan make:controller CursosController`

En el método index:

`$datos = SiriusCourseModel::all();`

`return response()->json($datos);`

En el método Show:

`$datos = SiriusCourseModel::where("DOCENTEID", "=", $id)->get();`

`return response()->json($datos);`

## Rutas
Agregar las siguientes líneas: 

`Route::get('/profesores/{id}', 'CursosController@index');` id representa el código del profesor y esta URI nos lista los cursos del profesor indicado.

`Route::get('/cursos/{NRC}', 'CursosController@show');` esta URI despliega los alumnos que asisten al curso del NRC indicado.

`Route::get('/cursos/{NRC}/info', 'CursosController@info');` esta URI despliega la información del curso seleccionado: sección, materia, facultad, horario, etc.