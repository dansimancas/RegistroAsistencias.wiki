## Modelos
Crear modelo SiriusCourseModel
Escribir en la terminal en el directorio RegistroAsistencias/server5
php artisan make:model SiriusCourseModel

Dentro del modelo:
`protected $table = 'SIRIUS_COURSES';`

Crear modelo SiriusStudentModel
Escribir en la terminal en el directorio RegistroAsistencias/server5
php artisan make:model SiriusStudentModel

protected $table = 'SIRIUS_STUDENTS';

## Controladores
Crear modelo ListarCursos
Escribir en la terminal en el directorio RegistroAsistencias/server5
`php artisan make:controller ListarCursos`

En el método index:
`$datos = SiriusCourseModel::all();
return response()->json($datos);`

En el método Show:
`$datos = SiriusCourseModel::where("DOCENTEID", "=", $id)->get();
return response()->json($datos);`

## Rutas
Agregar las siguientes líneas: 

`Route::get('/cursos', 'ListarCursos@index');
Route::get('{id}/cursos', 'ListarCursos@show');`
