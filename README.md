# Base de datos relacional integrada para el diagnóstico educativo de Catamarca

## Descripción del proyecto

Este proyecto desarrolla una base de datos relacional para integrar información territorial y educativa de la provincia de Catamarca, con especial atención a los departamentos donde se localizan comunidades indígenas.

El objetivo es organizar información proveniente de distintas fuentes en una estructura común que permita realizar consultas y análisis sobre la distribución de los establecimientos educativos, la matrícula de nivel primario, las condiciones institucionales y los resultados de desempeño en Lengua.

## Fuentes de información

Se utilizaron datos provenientes de:

- Instituto Nacional de Asuntos Indígenas (INAI).
- Padrón de Establecimientos Educativos.
- Relevamiento Anual 2024.
- Aprender 2024.

## Herramientas utilizadas

- PostgreSQL: creación y gestión de la base de datos relacional.
- pgAdmin 4: administración de la base e importación de archivos CSV.
- R y RStudio: conexión con PostgreSQL, consultas y elaboración de gráficos.
- SQL: creación de tablas, restricciones, vistas y consultas.

## Estructura de la base de datos

La base está organizada en siete tablas:

| Tabla | Registros |
|---|---:|
| departamento | 17 |
| segmento | 4 |
| comunidad | 11 |
| establecimiento | 1081 |
| matricula_primaria | 28 |
| condicion_institucional | 28 |
| desempeno_lengua | 112 |

La tabla `departamento` funciona como dimensión territorial común para integrar la información de las distintas fuentes.

El diagrama entidad-relación del modelo es el siguiente:

![Diagrama entidad-relación](der_catamarca.png)

## Archivos del proyecto
- `der_catamarca.png`: diagrama entidad-relación del modelo, elaborado manualmente en draw.io a partir de `crear_tablas.sql`. Muestra las siete tablas, sus claves primarias (PK) y foráneas (FK) y las cardinalidades.
- `der_catamarca.drawio`: archivo editable del diagrama, para abrirlo en draw.io.
- `crear_tablas.sql`: crea las tablas, define las claves y restricciones e incorpora los registros de departamento y segmento.
- `consultas.sql`: crea la vista de oferta educativa y contiene las consultas de análisis.
- `conexion_catamarca.R`: conecta R con PostgreSQL, recupera información y genera gráficos.
- `conexion_catamarca.sql`: contiene una consulta de verificación.
- Archivos `.csv`: contienen los datos que se importan a las tablas correspondientes.
- `grafico_rural.png` y `grafico_recursos.png`: gráficos generados desde R.

## Instrucciones para reproducir el proyecto

### 1. Crear la base de datos

Crear una base de datos en PostgreSQL desde pgAdmin 4.

### 2. Crear las tablas

Abrir el archivo `crear_tablas.sql` en el Query Tool de la base creada y ejecutar el script.

### 3. Importar los archivos CSV

Importar desde pgAdmin los siguientes archivos en sus respectivas tablas:

- `comunidad.csv` → comunidad
- `establecimiento.csv` → establecimiento
- `matricula_primaria.csv` → matricula_primaria
- `condicion_institucional.csv` → condicion_institucional
- `desempeno_lengua.csv` → desempeno_lengua

La importación se realiza en formato CSV, con encabezado y codificación UTF-8.

### 4. Ejecutar las consultas SQL

Abrir `consultas.sql` en el Query Tool y ejecutar el script para crear la vista y obtener los resultados de las consultas.

### 5. Conectar R con PostgreSQL

Abrir `conexion_catamarca.R` en RStudio y configurar los datos de conexión según la instalación local de PostgreSQL:

- Nombre de la base de datos.
- Servidor.
- Puerto.
- Usuario.

La contraseña se solicita al ejecutar el script.

Luego, ejecutar el archivo para recuperar los datos desde PostgreSQL y generar los gráficos.

## Resultados

El proyecto permite consultar e integrar información educativa de Catamarca mediante una base de datos relacional. También permite comparar la oferta educativa rural y urbana, analizar los recursos institucionales y explorar la distribución de la matrícula y los resultados de desempeño en Lengua.

Los gráficos generados desde R se guardan como archivos PNG en la carpeta del proyecto.
