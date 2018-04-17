# A4 de M7 PHP
El archivo index.php es unicamente de validacion del codigo
## PDO
El archivo DB.php es una clase extendida de PDO donde tenemos las funciones query(), getInstance(), bind(), execute() y resultSet();

### La función query() 
Prepara una sentencia sql.
### La funcion getInstance()
Crea una instancia para la base de datos.
### La funcion bind()
requiere dos parametros la clave, y el valor que le daremos, y esta funcion ejecutara un BindParam() enlazando la clave al valor y añadirá su tipo.
### La funcion Execute()
Simplemente ejecutará la sentencia guardada en $stmt.
### La función resultSet()
Nos retornará el resultado de la consulta en forma de array associativo.
### La función lastInsertId();
Nos devolverá el id del ultimo insert realizado en la tabla blog.
