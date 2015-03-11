## MODELOS
1. Crear modelo CoursesByTeacherModel

Escribir en la terminal en el directorio RegistroAsistencias/server5

`php artisan make:model CoursesByTeacherModel`

Dentro del modelo:

`protected $table = 'CoursesByTeacher';`

2. Crear modelo CoursesByStudentModel

Escribir en la terminal en el directorio RegistroAsistencias/server5

`php artisan make:model CoursesByStudentModel`

Dentro del modelo:

`protected $table = 'CoursesByStudent';`

3. Crear modelo StudentsByCourseModel

Escribir en la terminal en el directorio RegistroAsistencias/server5

`php artisan make:model StudentsByCourseModel`

Dentro del modelo:

`protected $table = 'StudentsByCourse';`

## CONTROLADOR
Crear controlador CoursesController

Escribir en la terminal en el directorio RegistroAsistencias/server5

`php artisan make:controller CoursesController`

En el método showCoursesByTeacher($id):
        
$data = CoursesByTeacherModel::where("TEACHERID", "=", $id)->get();
        
return response()->json($data);

- Se busca mostrar los cursos de un profesor al que tiene como código $id

En el método showStudentsByCourse($NRC):
       
$data = StudentsByCourseModel::where("NRC", "=", $NRC)->get();
        
return response()->json($data);

- Se busca mostrar los estudiantes de un curso al que tiene como NRC $NRC

En el método showCoursesByStudent($id):
        
$data = CoursesByStudentModel::where("STUDENTID", "=", $id)->get();
        
return response()->json($data);

- Se busca mostrar los cursos de un estudiante al que tiene como código $id

## Rutas
Agregar las siguientes líneas: 

Route::get('teacher/{id}/courses', 'CoursesController@showCoursesByTeacher');

//muestra cursos que dicta el profesor con código id. Devuelve colección de cursos.

Route::get('course/{NRC}/students', 'CoursesController@showStudentsByCourse');

//muestra la lista de estudiantes del curso NRC. Devuelve coleccción de estudiantes.

Route::get('/student/{id}/courses', 'CoursesController@showCoursesByStudent');

//muestra los cursos en los que esta inscrito el estudiante id. Devuelve colección de cursos.
