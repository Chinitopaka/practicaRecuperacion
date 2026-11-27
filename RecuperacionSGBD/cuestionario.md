# 📝 Cuestionario de recuperación en MariaDB

## 1. ¿Qué datos se habrían perdido si solo hubieras usado el respaldo de la Parte A?

Se habrían perdido los registros de Pedro Nunez y Laura Vega, porque los agregué después de generar el respaldo. Al restaurar únicamente esa copia, habría recuperado los cinco clientes originales. Para recuperar a Pedro y Laura fue necesario aplicar los cambios guardados en el binlog.

## 2. ¿Para qué sirve la opción `--master-data=2`?

Sirve para guardar en el respaldo el nombre del archivo binlog y la posición desde la que se deben leer los cambios posteriores. El valor `2` hace que la instrucción `CHANGE MASTER TO` quede como comentario y, por tanto, no se ejecute al importar el respaldo. En mi práctica quedaron registrados el archivo `mariadb-bin.000002` y la posición `375`.

## 3. ¿Por qué es necesario activar el binlog **antes** de que ocurra el error?

Porque MariaDB empieza a registrar los cambios en el binlog desde que se activa. Si lo hubiera activado después del borrado, las inserciones de Pedro y Laura no estarían en el registro y no podría recuperarlas a partir del respaldo de cinco clientes.

## 4. ¿Por qué se esperaron 5 segundos antes y después de anotar la hora?

La primera espera permitió anotar una hora posterior a las inserciones. La segunda dejó un margen entre esa hora y el `DELETE`. Así pude usar `2026-11-27 04:59:14` como punto de corte para incluir las dos inserciones y dejar fuera el borrado.