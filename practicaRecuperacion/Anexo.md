# 📚 Anexo de términos y herramientas

## 1. Respaldo lógico

Es una copia que guarda instrucciones SQL para reconstruir la estructura y cargar los datos de una base. En esta práctica quedó guardado en `respaldo_previo.sql` antes de realizar la migración.

## 2. `mariadb-dump`

Es la herramienta de terminal que usé para exportar `biblioteca`. Generé dos archivos con ella. El primero fue un respaldo para recuperar la base de origen. El segundo fue la exportación que cargué en `biblioteca_nueva`.

## 3. Checksum

Es un valor calculado a partir del contenido de una tabla. Sirve para comparar dos tablas en conjunto con otras comprobaciones, como el conteo de filas. En esta práctica, el checksum de cada tabla coincidió entre el origen y el destino.

