![Base de datos](https://github.com/Marends0416/equipo1_gaa_ppi2020/blob/master/Traducci%C3%B3n%20del%20modelo%20logico.png)

# Código
`USE bt3vysdgbpyr13kmaytv;
DROP TABLE IF EXISTS Usuario;
DROP TABLE IF EXISTS material;
DROP TABLE IF EXISTS ruta_ambiental;
DROP TABLE IF EXISTS Navegar;
DROP TABLE IF EXISTS consejo;
DROP TABLE IF EXISTS Pregunta;
DROP TABLE IF EXISTS Pregunta_logro;
DROP TABLE IF EXISTS logro;

CREATE TABLE Usuario (
codigoUser INT UNSIGNED AUTO_INCREMENT NOT NULL,
    nombre VARCHAR(50) NOT NULL,
    contrasena VARCHAR(50) NOT NULL,
    correo VARCHAR(50) NOT NULL,
    PRIMARY KEY (codigoUser)
);


CREATE TABLE material(
codigoMat INT UNSIGNED AUTO_INCREMENT NOT NULL,
categoria VARCHAR (25) NOT NULL,
nombre VARCHAR(50) NOT NULL,
imagen VARCHAR (100) NOT NULL,
PRIMARY KEY (codigoMat)
);


CREATE TABLE ruta_ambiental(
codigoR INT UNSIGNED AUTO_INCREMENT NOT NULL,
nombre VARCHAR (25) NOT NULL,
imagen VARCHAR(100) NOT NULL,
descripcion VARCHAR (25) NOT NULL,
PRIMARY KEY (codigoR)
);


CREATE TABLE Navegar (
codigoUser_Usuario INT UNSIGNED NOT NULL,
codigoMat_material INT UNSIGNED NOT NULL,
codigoR_ruta_ambiental INT UNSIGNED NOT NULL,
PRIMARY KEY (codigoUser_Usuario, codigoMat_material, codigoR_ruta_ambiental),
FOREIGN KEY (codigoUser_Usuario) REFERENCES Usuario(codigoUser),
FOREIGN KEY (codigoMat_material) REFERENCES material (codigoMat),
FOREIGN KEY (codigoR_ruta_ambiental) REFERENCES ruta_ambiental(codigoR)
);


CREATE TABLE consejo(
codigo_co INT UNSIGNED NOT NULL,
codigoMat_material INT UNSIGNED NOT NULL,
titulo VARCHAR(50) NOT NULL,
imagen VARCHAR(50) NOT NULL,
 descripcion VARCHAR(50) NOT NULL,
PRIMARY KEY (codigo_co, codigoMat_material),
FOREIGN KEY (codigoMat_material) REFERENCES material(codigoMat)
);


CREATE TABLE Pregunta(
codigoPr INT UNSIGNED NOT NULL,
codigoR_ruta_ambiental INT UNSIGNED NOT NULL,
titulo VARCHAR(50) NOT NULL,
imagen VARCHAR(50) NOT NULL,
 descripcion VARCHAR(50) NOT NULL,
respuesta VARCHAR(50) NOT NULL,
PRIMARY KEY (codigoPr, codigoR_ruta_ambiental),
FOREIGN KEY (codigoR_ruta_ambiental) REFERENCES ruta_ambiental (codigoR)
);


CREATE TABLE logro (
codigoL INT UNSIGNED AUTO_INCREMENT NOT NULL,
    titulo VARCHAR(50) NOT NULL,
    lista VARCHAR(50) NOT NULL,
    imagen VARCHAR(50) NOT NULL,
    PRIMARY KEY (codigoL)
);


CREATE TABLE Pregunta_logro (
codigoPr_Pregunta INT UNSIGNED NOT NULL,
codigoL_logro INT UNSIGNED NOT NULL,
puntuacion VARCHAR(10) NOT NULL,
PRIMARY KEY (codigoPr_Pregunta, codigoL_logro),
FOREIGN KEY (codigoPr_Pregunta) REFERENCES Pregunta(codigoPr),
FOREIGN KEY (codigoL_logro) REFERENCES logro (codigoL)
);`


 