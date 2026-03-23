# ACTIVIDAD_BD
Presentacion de actividad de base de datos
## Creacion Base de datos
CREATE DATABASE MIGUEL_MEJIA
USE MIGUEL_MEJIA
## Creacion de tablas con sus debida informacion
CREATE TABLE ROLES (
    id_rol VARCHAR(100) PRIMARY KEY,
    descripcion VARCHAR(100))
 
CREATE TABLE USUARIOS (
    id_usuario VARCHAR(100) PRIMARY KEY,
    nombre VARCHAR(150) ,
    identificacion VARCHAR(150) ,
    id_rol VARCHAR(100))
## Creacion de llaves Foraneas	
ALTER TABLE USUARIOS
	ADD CONSTRAINT fk_usuario_rol
        FOREIGN KEY (id_rol)
        REFERENCES ROLES(id_rol)
 
 
CREATE TABLE MATERIAS(
    id_materia VARCHAR(100) PRIMARY KEY,
    nombre_materia VARCHAR(150),
    id_usuario_profesor VARCHAR(100))
 
	
ALTER TABLE MATERIAS
    ADD CONSTRAINT fk_materia_profesor
        FOREIGN KEY (id_usuario_profesor)
        REFERENCES USUARIOS(id_usuario)
 
 
CREATE TABLE CLASES (
    id_clase INT PRIMARY KEY,
    salon VARCHAR(150) ,
    id_materia VARCHAR(100),
	id_usuario_estudiante VARCHAR(100))

ALTER TABLE CLASES
	ADD CONSTRAINT fk_clase_materia
        FOREIGN KEY (id_materia)
        REFERENCES MATERIAS(id_materia)
	
ALTER TABLE CLASES 
	ADD CONSTRAINT fk_clase_estudiante
		FOREIGN KEY (id_usuario_estudiante)
		REFERENCES USUARIOS(id_usuario)

## Insercion de informacion teniedo en cuenta orden de creacion en la tabla
INSERT INTO ROLES(descripcion) VALUES ('Rector'), ('Profesor'),('Estudiante')

INSERT INTO USUARIOS(nombre,identificacion,id_rol) VALUES ('Kevin Tacha','1234',1),('Nicolle Quintero','1235',2),('Karol Gil','1236',3)

INSERT INTO MATERIAS (nombre_materia,id_materia) VALUES ('ETL',2),('POO',2),('SGBD',2)

INSERT INTO CLASES(salon,id_usuario_estudiante,id_materi
