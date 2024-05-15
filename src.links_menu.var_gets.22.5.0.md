## var_gets

Construye una cadena de consulta GET a partir de un array de parámetros.


### Signatura

```php
private function var_gets(array $params_get): string|array

```
### Parámetros
- **$params_get:** (array) El array de parámetros GET.


### Retorna
- **string**: Retorna la cadena de consulta GET si todos los parámetros son válidos.
- **array**: Retorna la cadena de consulta GET si todos los parámetros son válidos.
  
- **array**:  Retorna un array con un mensaje de error si algún nombre de variable o valor está vacío.


### Explicación Detallada

Entrada de Parámetros: Toma un array llamado $params_get que contiene los nombres de las variables GET como claves y sus valores como valores asociados.

Inicialización: Inicializa una variable llamada $vars_get como una cadena vacía donde se construirá la cadena de consulta GET.

Iteración sobre el Array: Itera sobre cada par de clave-valor en el array $params_get.

Validación de Clave: Verifica si el nombre de la variable (clave) está vacío. Si lo está, devuelve un mensaje de error indicando que la clave está vacía y finaliza la ejecución.

Validación de Valor: Verifica si el valor asociado a la clave está vacío. Si lo está, devuelve un mensaje de error indicando que el valor está vacío y finaliza la ejecución.

Construcción de la Cadena GET: Concatena cada nombre de variable y su valor con el formato &nombre_variable=valor en la variable $vars_get.

Retorno: Retorna la cadena de consulta GET resultante si todos los parámetros son válidos. Si hay algún error, retorna un array con un mensaje de error indicando el problema encontrado.

Este proceso garantiza que se construya una cadena de consulta GET válida y bien formada, lo que es esencial para realizar solicitudes HTTP con parámetros GET.

### Ejemplos
```php
<?php
$validador = new links_menu();
$params_get = ['seccion' => 'contrato', 'accion' => 'alta', 'id' => '123'];
$resultado = $validador->var_gets($params_get);
if (is_string($resultado)) {
    echo "Cadena de consulta GET: $resultado";
} else {
    echo "Error: " . $resultado['mensaje'];
}

```

### Código de la Función
```php
private function var_gets(array $params_get): string|array
    {
        $vars_get = '';
        foreach ($params_get as $var=>$value){
            $var = trim($var);
            if($var === ''){
                return $this->error->error(mensaje: 'Error var esta vacio', data: $params_get, es_final: true);
            }
            $value = trim($value);
            if($value === ''){
                return $this->error->error(mensaje: 'Error value esta vacio', data: $params_get, es_final: true);
            }
            $vars_get.="&$var=$value";
        }
        return $vars_get;

    }
```