# Creacion de la tabla

     CREATE TABLE Attendance (
     Id INTEGER UNSIGNED NOT NULL AUTO_INCREMENT,
     StudentId VARCHAR(9) NOT NULL,
     CourseId VARCHAR(15) NOT NULL,
     Attendance int NOT NULL default '3' ,
     Date DATETIME NOT NULL,
     PRIMARY KEY(Id));