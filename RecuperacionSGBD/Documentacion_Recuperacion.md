# 🐱‍💻 DOCUMENTACIÓN DE RECUPERACIÓN DE UN SGBD EN MARIADB

## TECNOLÓGICO NACIONAL DE MÉXICO

### INSTITUTO TECNOLÓGICO DE MILPA ALTA II

**Ingeniería en Sistemas Computacionales**

---

**Alumno:** Rodriguez Ramirez Adrian

**Materia:** Administración de Base de Datos

**Docente:** Diego Alberto Bollas Paredes

**Actividad:** Práctica 1. Recuperación de una base de datos en MariaDB

**Fecha:** 26 de noviembre de 2026

---

# 1. Introducción 📚

En esta práctica trabajé con la base de datos `tienda` para comprobar dos formas de recuperar información en MariaDB. En la Parte A generé un respaldo, eliminé la base de prueba y la restauré para comprobar que regresaran los cinco clientes originales.

En la Parte B activé el registro binario, también llamado binlog. Después de generar otro respaldo, agregué dos clientes y simulé un borrado accidental. Finalmente, restauré el respaldo y apliqué los cambios registrados en el binlog hasta una hora anterior al borrado.

---

# 2. Preparación del entorno 💻

Realicé la práctica en Ubuntu dentro de WSL. Usé `sudo mariadb` para conectarme al servidor local y guardé los respaldos en `~/practica1`.

```bash
mkdir -p ~/practica1
```

```bash
cd ~/practica1
```

Antes de crear la base de prueba, verifiqué que no hubiera otra base llamada `tienda`.

```bash
sudo mariadb -e "SHOW DATABASES LIKE 'tienda';"
```

La consulta regresó al prompt sin listar ninguna base con ese nombre.

---

# 3. Parte A. Respaldo y restauración 💾

## 3.1 Creación de la base y los datos iniciales 🗃️

Abrí el cliente de MariaDB desde la terminal.

```bash
sudo mariadb
```

Creé la base `tienda` y la seleccioné para trabajar con ella.

```sql
CREATE DATABASE tienda;
```

```sql
USE tienda;
```

Creé la tabla `clientes` con un identificador automático, un nombre y un correo electrónico.

```sql
CREATE TABLE clientes (
    id INT AUTO_INCREMENT PRIMARY KEY,
    nombre VARCHAR(100),
    email VARCHAR(100)
);
```

Agregué los cinco clientes del ejercicio.

```sql
INSERT INTO clientes (nombre, email) VALUES
('Ana Torres', 'ana@correo.com'),
('Luis Perez', 'luis@correo.com'),
('Maria Gomez', 'maria@correo.com'),
('Carlos Ruiz', 'carlos@correo.com'),
('Sofia Diaz', 'sofia@correo.com');
```

Comprobé el total de registros.

```sql
SELECT COUNT(*) FROM clientes;
```

### Resultado obtenido

La consulta devolvió **5 clientes**. Este fue el estado inicial de la base antes de generar el respaldo.

![Conteo inicial de clientes](capturas/01_clientes_iniciales.png)

*Figura 1. Conteo de los cinco clientes iniciales de la base `tienda`.*

Salí del cliente para ejecutar el respaldo desde la terminal de Ubuntu.

```sql
EXIT;
```

---

## 3.2 Generación del respaldo 📦

Usé `mariadb-dump` para guardar la estructura y los datos de `tienda` en un archivo SQL. Con `--databases`, el respaldo incluye las instrucciones para crear y seleccionar la base al restaurarla.

```bash
sudo mariadb-dump --databases tienda > tienda_backup.sql
```

```bash
ls -lh tienda_backup.sql
```

### Resultado obtenido

La terminal mostró que `tienda_backup.sql` se creó y que su tamaño era **2.5K**.

![Archivo del respaldo lógico de tienda](capturas/02_respaldo.png)

*Figura 2. Respaldo `tienda_backup.sql` y tamaño mostrado en la terminal.*

---

## 3.3 Simulación del borrado 🗑️

Entré de nuevo a MariaDB y eliminé la base de prueba que acababa de respaldar.

```bash
sudo mariadb
```

```sql
DROP DATABASE tienda;
```

Después consulté la lista de bases para comprobar el resultado.

```sql
SHOW DATABASES;
```

### Resultado obtenido

`tienda` dejó de aparecer en la lista. Las bases `biblioteca` y `biblioteca_nueva`, correspondientes a la práctica anterior, seguían presentes.

![Listado de bases después del borrado simulado](capturas/03_borrado_simulado.png)

*Figura 3. Lista de bases después del borrado, donde `tienda` ya no aparece.*

```sql
EXIT;
```

---

## 3.4 Restauración y verificación 🔄

Desde la terminal, cargué el archivo SQL con el cliente de MariaDB. Después consulté la tabla para comprobar qué registros regresaron.

```bash
sudo mariadb < tienda_backup.sql
```

```bash
sudo mariadb -e "SELECT * FROM tienda.clientes;"
```

### Resultado obtenido

La consulta volvió a mostrar a **Ana Torres, Luis Perez, Maria Gomez, Carlos Ruiz y Sofia Diaz**, con sus identificadores y correos. Así comprobé que el respaldo permitió recuperar los cinco registros iniciales.

![Cinco clientes restaurados desde el respaldo](capturas/04_restauracion.png)

*Figura 4. Restauración de `tienda_backup.sql` y consulta de los cinco clientes recuperados.*

---

# 4. Parte B. Recuperación a un punto en el tiempo con el binlog 🕒

## 4.1 Activación del registro binario ⚙️

Primero consulté el estado del binlog.

```bash
sudo mariadb -e "SHOW VARIABLES LIKE 'log_bin';"
```

La consulta mostró `OFF`. Abrí el archivo de configuración del servidor.

```bash
sudo nano /etc/mysql/mariadb.conf.d/50-server.cnf
```

En el primer intento, el reinicio falló porque MariaDB buscó el índice del binlog en `/var/lib/mysql`. Revisé el registro del servicio para identificar la causa.

```bash
sudo journalctl -u mariadb.service -n 40 --no-pager
```

El registro mostraba que mi instalación usaba `/var/lib/mariadb`. Corregí la ruta bajo la sección `[mariadbd]` y dejé esta configuración:

```ini
[mariadbd]
log_bin = /var/lib/mariadb/mariadb-bin
server_id = 1
```

Guardé el archivo, reinicié el servicio y consulté otra vez el estado del registro binario.

```bash
sudo systemctl restart mariadb
```

```bash
sudo mariadb -e "SHOW VARIABLES LIKE 'log_bin';"
```

### Resultado obtenido

Después de corregir la ruta, MariaDB inició y la variable `log_bin` mostró **`ON`**.

![Registro binario activado en MariaDB](capturas/05_binlog_activo.png)

*Figura 5. Consulta que confirma que el registro binario está activo.*

---

## 4.2 Respaldo con la posición del binlog 📍

Generé un respaldo de `tienda` antes de insertar clientes nuevos. `--flush-logs` rotó el registro y `--master-data=2` guardó las coordenadas del binlog como un comentario en el archivo SQL.

```bash
sudo mariadb-dump --databases tienda --flush-logs --master-data=2 > tienda_pitr.sql
```

Busqué la línea que contiene el nombre del archivo y la posición.

```bash
grep "CHANGE MASTER" tienda_pitr.sql
```

### Resultado obtenido

El respaldo registró el archivo **`mariadb-bin.000002`** y la posición inicial **`375`**. Usé esos datos más adelante para comenzar la recuperación desde el punto que correspondía al respaldo.

![Archivo y posición del binlog guardados en el respaldo](capturas/06_posicion_binlog.png)

*Figura 6. Coordenadas registradas en `tienda_pitr.sql` para iniciar la lectura del binlog.*

---

## 4.3 Inserción de registros nuevos y hora de corte 🕒

Entré a MariaDB y seleccioné `tienda`.

```bash
sudo mariadb
```

```sql
USE tienda;
```

Inserté a Pedro Nunez y Laura Vega después de generar el respaldo.

```sql
INSERT INTO clientes (nombre, email) VALUES
('Pedro Nunez', 'pedro@correo.com'),
('Laura Vega', 'laura@correo.com');
```

Consulté el total de clientes. Después esperé unos segundos y registré la hora con `NOW()` para usarla como punto de corte anterior al borrado.

```sql
SELECT COUNT(*) FROM clientes;
```

```sql
SELECT NOW();
```

### Resultado obtenido

El conteo subió a **7 clientes**. La hora de corte que registré en MariaDB fue **`2026-11-27 04:59:14`**, tal como apareció en la terminal.

![Siete clientes y hora de corte de MariaDB](capturas/07_clientes_nuevos_y_hora.png)

*Figura 7. Conteo después de las dos inserciones y hora de corte registrada con `NOW()`.*

---

## 4.4 Simulación del borrado de registros 🗑️

Después de registrar la hora y dejar pasar unos segundos, ejecuté el borrado en la tabla de prueba. Luego consulté el conteo.

```sql
DELETE FROM clientes;
```

```sql
SELECT COUNT(*) FROM clientes;
```

### Resultado obtenido

MariaDB reportó **7 filas afectadas**. La consulta posterior devolvió **0 clientes**, porque la tabla quedó vacía.

![Borrado de siete clientes y conteo final en cero](capturas/08_borrado_clientes.png)

*Figura 8. Borrado simulado y comprobación de que la tabla quedó sin registros.*

```sql
EXIT;
```

---

## 4.5 Restauración del respaldo para PITR 🔄

Volví a cargar `tienda_pitr.sql` y consulté el número de clientes recuperados.

```bash
sudo mariadb < tienda_pitr.sql
```

```bash
sudo mariadb -e "SELECT COUNT(*) AS clientes FROM tienda.clientes;"
```

### Resultado obtenido

Regresaron **5 clientes**. Pedro Nunez y Laura Vega todavía faltaban porque se agregaron después de generar ese respaldo.

![Cinco clientes después de restaurar tienda_pitr.sql](capturas/09_restauracion_pitr.png)

*Figura 9. Conteo de clientes después de restaurar el respaldo, antes de aplicar el binlog.*

---

## 4.6 Aplicación del binlog y verificación final ✅

Usé `mariadb-binlog` para leer el archivo desde la posición **375** y detener la lectura en la hora de corte. La tubería `|` envió los eventos seleccionados al cliente MariaDB para aplicarlos.

```bash
sudo mariadb-binlog --start-position=375 \
  --stop-datetime="2026-11-27 04:59:14" \
  /var/lib/mariadb/mariadb-bin.000002 | sudo mariadb
```

Consulté la tabla para comprobar cuántos registros quedaron y verificar que aparecieran los dos clientes nuevos.

```bash
sudo mariadb -e "SELECT * FROM tienda.clientes;"
```

### Resultado obtenido

La consulta mostró **7 clientes**. Pedro Nunez apareció con el identificador **6** y Laura Vega con el **7**. Se recuperaron las dos inserciones posteriores al respaldo y el borrado simulado quedó fuera del tramo aplicado.

![Siete clientes recuperados después de aplicar el binlog](capturas/10_recuperacion_binlog.png)

*Figura 10. Aplicación del binlog y verificación de los siete clientes, incluidos Pedro Nunez y Laura Vega.*

---

# 5. Resumen de resultados 📊

| Momento de la práctica | Clientes |
|---|---:|
| Creación de los datos iniciales | 5 |
| Restauración del respaldo en la Parte A | 5 |
| Inserción de Pedro Nunez y Laura Vega | 7 |
| Borrado simulado de los registros | 0 |
| Restauración de `tienda_pitr.sql` | 5 |
| Recuperación final con el binlog | **7** |

---

# 6. Conclusiones 📝

En la Parte A comprobé que un respaldo lógico puede reconstruir una base después de eliminarla. Al restaurar `tienda_backup.sql`, volví a consultar los cinco clientes originales con sus nombres y correos.

En la Parte B vi qué pasa con los datos agregados después de un respaldo. Al restaurar `tienda_pitr.sql`, regresaron cinco clientes. Para recuperar a Pedro y Laura necesité aplicar el binlog desde la posición guardada y detenerme antes del borrado. La última consulta mostró los siete clientes y confirmó que la recuperación llegó al estado que buscaba.

