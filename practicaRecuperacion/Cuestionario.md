# 📝 Cuestionario de migración en MariaDB

## 1. ¿Por qué se hace un respaldo antes de migrar?

Se hace para tener una copia de la base de origen antes de hacer la migración. Si durante el proceso se pierden datos o se modifica algo por error, el respaldo permite restaurar la base al estado en que se encontraba cuando se generó la copia.

## 2. ¿Para qué sirve la opción `--single-transaction`?

Sirve para exportar las tablas transaccionales, como las de InnoDB, a partir de una misma vista de los datos. Así, si alguien modifica registros mientras se genera la exportación, el archivo conserva los datos del momento en que se tomó esa vista.

## 3. ¿Qué diferencia hay entre exportar con y sin `--databases`?

Con `--databases`, el archivo contiene instrucciones para crear y seleccionar la base de origen. En la práctica usé esa opción para el respaldo de `biblioteca`. Para el archivo de migración omití la opción, de modo que pude seleccionar `biblioteca_nueva` al momento de importar.

## 4. ¿Qué dos pruebas permiten confirmar que los datos migraron sin pérdidas?

Primero comparé el número de filas con `COUNT(*)`. En ambas bases aparecieron 3 autores y 4 libros. Después comparé los checksums de cada tabla. En el origen y el destino, `autores` obtuvo `4192191419` y `libros` obtuvo `1759993422`. El conteo verificó la cantidad de registros y los checksums sirvieron para contrastar su contenido.

## 5. Si el destino estuviera en otro servidor, ¿qué paso adicional sería necesario?

Tendría que transferir `biblioteca_migracion.sql` al servidor de destino. Una vez transferido, crearía la base allá, importaría el archivo y repetiría las comprobaciones en ese servidor.