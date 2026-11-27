# 📚 Anexo de términos y herramientas

## 1. Respaldo lógico 💾

Es una copia que guarda instrucciones SQL para reconstruir la estructura y volver a cargar los datos. En la Parte A generé `tienda_backup.sql` y lo usé para recuperar la base `tienda` después de eliminarla. La consulta posterior mostró los cinco clientes originales.

## 2. `mariadb-dump` 📦

Es la herramienta de terminal que usé para generar los archivos SQL del respaldo. La opción `--databases tienda` incluye instrucciones para crear y seleccionar la base al restaurarla. En la Parte B, `--flush-logs` hizo que MariaDB rotara el registro y `--master-data=2` guardó las coordenadas del binlog como un comentario en `tienda_pitr.sql`.

## 3. Recuperación a un punto en el tiempo (PITR) 🕒

Consiste en restaurar un respaldo y después aplicar los cambios del binlog hasta un punto determinado. En esta práctica, restaurar `tienda_pitr.sql` devolvió cinco clientes. Aplicar los eventos posteriores al respaldo hasta la hora de corte recuperó a los dos clientes que faltaban.

