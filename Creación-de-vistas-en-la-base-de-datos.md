# Vistas en MySQL
##Vista StudentsByCourse
Accedemos a nuestra base de datos (en Ubuntu), con el terminal:

` mysql -u root -p`

`use rao;`

Creando la vista:

     
     create view StudentsByCourse as select

     -> a.NRC_PERIODO_KEY as NRC,

     -> a.NOMBREASIGNATURA as SUBJECT,

     -> a.DOCENTEID as TEACHERID,

    -> b.ID as STUDENTID,

    -> b.NOMBRES as NAMES,

    -> b.APELLIDOS as LASTNAMES,

    -> b.PROGRAMA as PROGRAM,

    -> b.EMAIL as EMAIL

    -> from SIRIUS_COURSES as a,

    -> SIRIUS_STUDENTS as b,

    -> SIRIUS_SAVIOEXTERNAL as c,

    -> SIRIUS_TEACHERS as d

    -> where a.DOCENTEID = d.ID and c.IDNUMBER = a.NRC_PERIODO_KEY and b.ID = c.USERNAME

    -> ORDER BY a.NOMBREASIGNATURA ASC;

## VistaCoursesByTeacher

    create view CoursesByTeacher as select

    a.NOMBREASIGNATURA as SUBJECTNAME,

    a.NRC_PERIODO_KEY as NRC,

    a.SECCION as SECTION,

    a.DOCENTEID as TEACHERID,

    b.NOMBRES as NAMES,

    b.APELLIDOS as LASTNAMES

    from SIRIUS_COURSES as a,

    SIRIUS_TEACHERS as b

    where a.DOCENTEID = b.ID

    ORDER BY a.DOCENTEID;


## CoursesByStudent

    create view CoursesByStudent as select

    b.USERNAME as STUDENTID,

    a.NOMBREASIGNATURA as SUBJECTNAME,

    a.NRC_PERIODO_KEY as NRC,

    a.SECCION as SECTION,

    c.DOCENTEID as TEACHERID,

    c.NOMBRES as NAMES,

    c.APELLIDOS as LASTNAMES

    from SIRIUS_COURSES as a,

    SIRIUS_SAVIOEXTERNAL as b,

    SIRIUS_TEACHERS as c,

    SIRIUS_STUDENTS as d

    where b.USERNAME = d.ID and 

    b.IDNUMBER  = C.NRC_PERIODO_KEY 

    and c.ID = a.DOCENTEID
    
    and b.ROLE = 'student'

    ORDER BY b.USERNAME;
