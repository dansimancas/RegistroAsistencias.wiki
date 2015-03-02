# Esquema visual del modelo
![Modelo de la base de datos](https://raw.githubusercontent.com/dansimancas/RegistroAsistencias/master/docs/imagenes/modelo.png)

## SIRIUS_PERSONAS
Tabla con información de todo usuario en SIRIUS

## SIRIUS_TEACHERS
Profesores con sus datos de contacto

## SIRIUS_STUDENTS
Estudiantes con sus datos de contacto

## SIRIUS_COURSES
Cursos activos en SIRIUS y los del semestre inmediatamente anterior.

* NRC_PERIODO_KEY: Llave constituida por NRC-PERIODOACADEMICO, igual que IDNUMBER en SIRIUS_SAVIOEXTERNAL

## SIRIUS_SAVIOEXTERNAL
Relación de cursos, estudiantes y profesores

* IDNUMBER: Llave constituida por NRC-PERIODOACADEMICO, igual que NRC_PERIODO_KEY en SIRIUS_COURSES

## SIRIUS_COURSES_INFO
Información estadística, no usar.