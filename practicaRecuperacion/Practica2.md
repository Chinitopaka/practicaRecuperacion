# 🐱‍💻 DOCUMENTACIÓN DE MIGRACIÓN DE BASES DE DATOS EN MARIADB

## TECNOLÓGICO NACIONAL DE MÉXICO

### INSTITUTO TECNOLÓGICO DE MILPA ALTA II

**Ingeniería en Sistemas Computacionales**

---

**Alumno:** Rodriguez Ramirez Adrian

**Materia:** Administración de Base de Datos

**Docente:** Diego Alberto Bollas Paredes

**Actividad:** Práctica 2. Migración de una base de datos en MariaDB

**Fecha:** 26 de noviembre de 2026

---

# 1. Introducción 📚

En esta práctica migré la base de datos `biblioteca` a una base nueva llamada `biblioteca_nueva`. Las dos bases se encuentran en el mismo servidor MariaDB. El objetivo fue trasladar las tablas `autores` y `libros`, sus registros, la vista `v_libros_autor` y la clave foránea que relaciona cada libro con su autor.

Para verificar la migración, comparé los conteos y los checksums de las tablas. También consulté la vista en el destino y probé la clave foránea intentando insertar un libro con un autor inexistente.

---

# 2. Desarrollo 💻

## 2.1 Preparación del entorno 🛠️

Realicé la práctica en Ubuntu dentro de WSL. Preparé la carpeta `practica2` para guardar el respaldo y el archivo de migración.

```bash
mkdir -p ~/practica2
```

```bash
cd ~/practica2
```

## 2.2 Paso 1. Creación de la base de origen 🗃️

### Código utilizado

Abrí el cliente de MariaDB desde la terminal de Ubuntu.

```bash
sudo mariadb
```

Dentro de MariaDB, creé y seleccioné la base de origen.

```sql
CREATE DATABASE biblioteca;
```

```sql
USE biblioteca;
```

Creé la tabla `autores` para guardar el nombre y el país de cada autor.

```sql
CREATE TABLE autores (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100) NOT NULL,
    pais VARCHAR(50)
);
```

Creé la tabla `libros`. La columna `autor_id` tiene una clave foránea que hace referencia a `autores(id)`.

```sql
CREATE TABLE libros (
    id INT AUTO_INCREMENT PRIMARY KEY,
    titulo VARCHAR(150) NOT NULL,
    anio INT,
    autor_id INT NOT NULL,
    FOREIGN KEY (autor_id) REFERENCES autores(id)
);
```

Inserté los tres autores.

```sql
INSERT INTO autores (nombre, pais) VALUES
('Gabriel Garcia Marquez', 'Colombia'),
('Julio Cortazar', 'Argentina'),
('Octavio Paz', 'Mexico');
```

Inserté los cuatro libros con el identificador de su autor.

```sql
INSERT INTO libros (titulo, anio, autor_id) VALUES
('Cien anos de soledad', 1967, 1),
('El amor en los tiempos del colera', 1985, 1),
('Rayuela', 1963, 2),
('El laberinto de la soledad', 1950, 3);
```

Creé una vista que reúne el título, el año y el nombre del autor.

```sql
CREATE VIEW v_libros_autor AS
SELECT l.titulo, l.anio, a.nombre AS autor
FROM libros l
JOIN autores a ON a.id = l.autor_id;
```

Consulté la vista para revisar los registros del origen.

```sql
SELECT * FROM v_libros_autor;
```

### Resultado obtenido

La consulta devolvió cuatro filas. Cada fila mostró el título del libro, su año y el nombre de su autor.

![Consulta de la vista en la base de origen](capturas/01_origen.png)

*Figura 1. Vista de los cuatro libros con sus autores en la base de origen `biblioteca`.*

Después de consultar la vista, regresé a la terminal de Ubuntu.

```sql
EXIT;
```

---

## 2.3 Paso 2. Registro de los datos del origen 🔢

Consulté el número de registros y el checksum de cada tabla para tener una referencia antes de migrar.

```bash
sudo mariadb -e "
SELECT COUNT(*) AS autores FROM biblioteca.autores;
SELECT COUNT(*) AS libros FROM biblioteca.libros;
CHECKSUM TABLE biblioteca.autores, biblioteca.libros;"
```

### Resultado obtenido

La tabla `autores` tenía **3 registros** y su checksum fue `4192191419`. La tabla `libros` tenía **4 registros** y su checksum fue `1759993422`.

![Conteos y checksums de la base de origen](capturas/02_conteos_origen.png)

*Figura 2. Conteos de registros y checksums de las tablas `autores` y `libros` en el origen.*

---

## 2.4 Pasos 3 y 4. Respaldo previo y exportación 💾

Generé primero `respaldo_previo.sql` como copia de seguridad. La opción `--databases` incluye las instrucciones para crear y seleccionar `biblioteca` al restaurar el respaldo.

```bash
sudo mariadb-dump --databases biblioteca > respaldo_previo.sql
```

```bash
ls -lh respaldo_previo.sql
```

Después generé `biblioteca_migracion.sql`. Esta exportación omite `--databases` para poder importar el contenido en `biblioteca_nueva`.

```bash
sudo mariadb-dump --single-transaction --routines --triggers --events biblioteca > biblioteca_migracion.sql
```

Mostré ambos archivos y sus tamaños en la terminal.

```bash
ls -lh respaldo_previo.sql biblioteca_migracion.sql
```

### Resultado obtenido

La terminal mostró `respaldo_previo.sql` con un tamaño de **4.9K** y `biblioteca_migracion.sql` con un tamaño de **4.7K**.

![Respaldo previo y archivo de migración](capturas/03_respaldos.png)

*Figura 3. Archivos SQL del respaldo previo y de la migración, con los tamaños que mostró `ls -lh`.*

---

## 2.5 Pasos 5 y 6. Creación del destino e importación 📥

Creé la base de destino `biblioteca_nueva`.

```bash
sudo mariadb -e "CREATE DATABASE biblioteca_nueva;"
```

Importé el archivo de migración en esa base.

```bash
sudo mariadb biblioteca_nueva < biblioteca_migracion.sql
```

### Resultado obtenido

La terminal regresó al prompt después de ejecutar ambos comandos. La importación no mostró errores. Para comprobar el contenido importado, seguí con las consultas al destino.

![Creación del destino e importación del archivo SQL](capturas/04_importacion.png)

*Figura 4. Creación de `biblioteca_nueva` e importación de `biblioteca_migracion.sql`.*

---

## 2.6 Paso 7.1. Comparación de conteos y checksums 🔍

Repetí las consultas de conteo y checksum en las tablas de `biblioteca_nueva`.

```bash
sudo mariadb -e "
SELECT COUNT(*) AS autores FROM biblioteca_nueva.autores;
SELECT COUNT(*) AS libros FROM biblioteca_nueva.libros;
CHECKSUM TABLE biblioteca_nueva.autores, biblioteca_nueva.libros;"
```

### Resultado obtenido

En el destino aparecieron los mismos **3 autores** y **4 libros**. El checksum de `autores` fue `4192191419` y el de `libros` fue `1759993422`. Los dos valores coincidieron con los registrados en el origen.

![Conteos y checksums de la base de destino](capturas/05_conteos_destino.png)

*Figura 5. Conteos y checksums en `biblioteca_nueva`, con los mismos valores que en el origen.*

---

## 2.7 Paso 7.2. Verificación de la vista 📖

Consulté `v_libros_autor` en la base de destino.

```bash
sudo mariadb -e "SELECT * FROM biblioteca_nueva.v_libros_autor;"
```

### Resultado obtenido

La vista mostró los mismos cuatro libros que en `biblioteca`, con sus años y autores. Así comprobé que la vista seguía funcionando después de la importación.

![Consulta de la vista en la base de destino](capturas/06_vista_destino.png)

*Figura 6. Consulta de los cuatro libros con sus autores en la base de destino.*

---

## 2.8 Paso 7.3. Prueba de la clave foránea 🔗

Intenté registrar un libro con `autor_id = 999`. Ese identificador no existe en la tabla `autores`.

```bash
sudo mariadb -e "INSERT INTO biblioteca_nueva.libros (titulo, anio, autor_id) VALUES ('Prueba', 2020, 999);"
```

### Resultado obtenido

MariaDB mostró `ERROR 1452 (23000)` e indicó que falló la restricción de clave foránea. El libro de prueba no se insertó. El rechazo confirmó que el destino exige que cada libro tenga un autor existente.

![Rechazo de la inserción con un autor inexistente](capturas/07_clave_foranea.png)

*Figura 7. MariaDB rechazó la inserción del libro de prueba con el autor 999.*

---

## 2.9 Paso 7.4. Verificación de la estructura 🛠️

Revisé la definición de la tabla `libros` en el destino.

```bash
sudo mariadb -e "SHOW CREATE TABLE biblioteca_nueva.libros\G"
```

### Resultado obtenido

La salida mostró que `id` es la clave primaria. También apareció la restricción `libros_ibfk_1`, que vincula `libros.autor_id` con `autores.id`.

![Definición de la tabla libros en el destino](capturas/08_estructura.png)

*Figura 8. Definición de la tabla `libros` con la clave foránea que hace referencia a `autores(id)`.*

---

## 2.10 Paso 8. Tabla de resultados 📊

| Comprobación | Origen `biblioteca` | Destino `biblioteca_nueva` | ¿Coincide? |
|---|---|---|---|
| Filas en `autores` | 3 | 3 | Sí |
| Filas en `libros` | 4 | 4 | Sí |
| Checksum de `autores` | `4192191419` | `4192191419` | Sí |
| Checksum de `libros` | `1759993422` | `1759993422` | Sí |
| Vista `v_libros_autor` funciona | Sí, muestra 4 libros | Sí, muestra los mismos 4 libros | Sí |
| Clave foránea `libros.autor_id` → `autores.id` | Definida al crear `libros` | Presente y comprobada con el rechazo del autor 999 | Sí |

---

# 3. Conclusiones 📝

Aprendí a generar un respaldo antes de migrar y a preparar una exportación que pudiera importar en una base con otro nombre. También aprendí a verificar la migración con los resultados de las consultas. En mi caso, las dos bases mostraron 3 autores y 4 libros, y los checksums de las tablas coincidieron.

La consulta de la vista devolvió los mismos cuatro libros con sus autores. Además, MariaDB rechazó el intento de registrar un libro con el autor 999 y `SHOW CREATE TABLE` mostró que la relación entre `libros` y `autores` seguía definida en el destino. 