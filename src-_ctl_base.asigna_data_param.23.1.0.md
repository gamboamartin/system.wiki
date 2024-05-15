## asigna_data_param

Esta función asigna un valor de un objeto `stdClass` a un array de parámetros, utilizando una clave específica.


### Signatura

```php
private function asigna_data_param(stdClass $data_init, string $key, array $params): array
```
### Parámetros
- `$data_init` (*stdClass*): El objeto `stdClass` que contiene los datos iniciales.
- `$key` (*string*): La clave que se utilizará para acceder al valor en el objeto `$data_init`.
- `$params` (*array*): El array de parámetros al que se agregará el valor.


### Retorna
- Retorna un array de parámetros actualizado con el valor correspondiente a la clave especificada en `$data_init`.
- Si hay algún error, retorna un array con un mensaje de error indicando el problema encontrado.


### Explicación Detallada

Paso 1: Definición de la Función

La función asigna_data_param toma tres parámetros: $data_init, $key, y $params. Su objetivo es asignar un valor de un objeto stdClass a un array de parámetros, utilizando una clave específica.

Paso 2: Validación de la Clave

Se realiza una validación para asegurarse de que la clave $key no esté vacía. Si está vacía, se devuelve un mensaje de error indicando que la clave está vacía.

Paso 3: Validación de la Existencia de la Clave en el Objeto $data_init

Se crea un array $keys que contiene la clave $key.

Se utiliza la instancia de la clase validacion para validar la existencia de la clave $key en el objeto $data_init. Si la validación falla (es decir, la clave no existe en el objeto $data_init), se devuelve un mensaje de error indicando que no se pudo validar $data_init.

Paso 4: Asignación del Valor al Array de Parámetros

Se asigna el valor correspondiente a la clave $key del objeto $data_init al array de parámetros $params.

El array $params se actualiza con el nuevo par clave-valor.

Paso 5: Retorno de Resultados

Se devuelve el array $params actualizado con el valor correspondiente a la clave especificada en $data_init.

Si se encontró algún error durante el proceso, se devuelve un array con un mensaje de error indicando el problema encontrado.

Resumen

La función asigna_data_param es responsable de asignar un valor de un objeto stdClass a un array de parámetros, utilizando una clave específica. Realiza validaciones para garantizar que la clave no esté vacía y que exista en el objeto $data_init. Luego, asigna el valor al array de parámetros y devuelve el array actualizado. Si se encuentra algún error durante el proceso, devuelve un mensaje de error.

### Ejemplos
```php
$data_init = new stdClass();
$data_init->key = 'value';

$key = 'key';
$params = array();

$result = asigna_data_param($data_init, $key, $params);
if (is_array($result)) {
    // Manejo de error
} else {
    // Procesamiento exitoso
}

```

### Código de la Función
```php
private function asigna_data_param(stdClass $data_init, string $key, array $params): array
    {
        $key = trim($key);
        if($key === ''){
            return $this->error->error(mensaje: 'Error key esta vacio', data: $key, es_final: true);
        }
        $keys = array($key);
        $valida = (new validacion())->valida_existencia_keys(keys: $keys,registro:  $data_init);
        if(errores::$error){
            return $this->error->error(mensaje: 'Error al validar data_init', data: $valida);
        }
        $params[$key] = $data_init->$key;
        return $params;
    }
```