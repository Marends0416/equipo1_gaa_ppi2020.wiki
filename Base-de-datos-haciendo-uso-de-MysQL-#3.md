![Base de datos](https://github.com/Marends0416/equipo1_gaa_ppi2020/blob/master/Traducci%C3%B3n%20del%20modelo%20logico.png)

# Código
`USE bt3vysdgbpyr13kmaytv;<br>
<br>
DROP TABLE IF EXISTS Usuario;<br>
DROP TABLE IF EXISTS material;<br>
DROP TABLE IF EXISTS ruta_ambiental;<br>
DROP TABLE IF EXISTS Navegar;<br>
DROP TABLE IF EXISTS consejo;<br>
DROP TABLE IF EXISTS Pregunta;<br>
DROP TABLE IF EXISTS Pregunta_logro;<br>
DROP TABLE IF EXISTS logro;<br>
<br>
CREATE TABLE Usuario (<br>
codigoUser INT UNSIGNED AUTO_INCREMENT NOT NULL,<br>
    nombre VARCHAR(50) NOT NULL,<br>
    contrasena VARCHAR(50) NOT NULL,<br>
    correo VARCHAR(50) NOT NULL,<br>
    PRIMARY KEY (codigoUser)<br>
);<br>


CREATE TABLE material(<br>
codigoMat INT UNSIGNED AUTO_INCREMENT NOT NULL,<br>
categoria VARCHAR (25) NOT NULL,<br>
nombre VARCHAR(50) NOT NULL,<br>
imagen VARCHAR (100) NOT NULL,<br>
PRIMARY KEY (codigoMat)<br>
);<br>
<br>

CREATE TABLE ruta_ambiental(<br>
codigoR INT UNSIGNED AUTO_INCREMENT NOT NULL,<br>
nombre VARCHAR (25) NOT NULL,<br>
imagen VARCHAR(100) NOT NULL,<br>
descripcion VARCHAR (25) NOT NULL,<br>
PRIMARY KEY (codigoR)<br>
);<br>


CREATE TABLE Navegar (<br>
codigoUser_Usuario INT UNSIGNED NOT NULL,<br>
codigoMat_material INT UNSIGNED NOT NULL,<br>
codigoR_ruta_ambiental INT UNSIGNED NOT NULL,<br>
PRIMARY KEY (codigoUser_Usuario, codigoMat_material, codigoR_ruta_ambiental),<br>
FOREIGN KEY (codigoUser_Usuario) REFERENCES Usuario(codigoUser),<br>
FOREIGN KEY (codigoMat_material) REFERENCES material (codigoMat),<br>
FOREIGN KEY (codigoR_ruta_ambiental) REFERENCES ruta_ambiental(codigoR)<br>
);<br>
<br>

CREATE TABLE consejo(<br>
codigo_co INT UNSIGNED NOT NULL,<br>
codigoMat_material INT UNSIGNED NOT NULL,<br>
titulo VARCHAR(50) NOT NULL,<br>
imagen VARCHAR(50) NOT NULL,<br>
 descripcion VARCHAR(50) NOT NULL,<br>
PRIMARY KEY (codigo_co, codigoMat_material),<br>
FOREIGN KEY (codigoMat_material) REFERENCES material(codigoMat)<br>
);<br>
<br>

CREATE TABLE Pregunta(<br>
codigoPr INT UNSIGNED NOT NULL,<br>
codigoR_ruta_ambiental INT UNSIGNED NOT NULL,<br>
titulo VARCHAR(50) NOT NULL,<br>
imagen VARCHAR(50) NOT NULL,<br>
 descripcion VARCHAR(50) NOT NULL,<br>
respuesta VARCHAR(50) NOT NULL,<br>
PRIMARY KEY (codigoPr, codigoR_ruta_ambiental),<br>
FOREIGN KEY (codigoR_ruta_ambiental) REFERENCES ruta_ambiental (codigoR)<br>
);<br>
<br>

CREATE TABLE logro (<br>
codigoL INT UNSIGNED AUTO_INCREMENT NOT NULL,<br>
    titulo VARCHAR(50) NOT NULL,<br>
    lista VARCHAR(50) NOT NULL,<br>
    imagen VARCHAR(50) NOT NULL,<br>
    PRIMARY KEY (codigoL)<br>
);<br>
<br>

CREATE TABLE Pregunta_logro (<br>
codigoPr_Pregunta INT UNSIGNED NOT NULL,<br>
codigoL_logro INT UNSIGNED NOT NULL,<br>
puntuacion VARCHAR(10) NOT NULL,<br>
PRIMARY KEY (codigoPr_Pregunta, codigoL_logro),<br>
FOREIGN KEY (codigoPr_Pregunta) REFERENCES Pregunta(codigoPr),<br>
FOREIGN KEY (codigoL_logro) REFERENCES logro (codigoL)<br>
);`


 