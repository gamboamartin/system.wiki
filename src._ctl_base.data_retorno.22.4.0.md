## data_retorno

Este método se utiliza para obtener los datos de retorno, que incluyen el nombre de la sección de retorno y el ID de retorno. Estos valores pueden ser modificados mediante el envío de datos POST.




### Signatura

```php

private function data_retorno(): array|stdClass
```
### Parámetros
**Sin parametros**


### Retorna
* **array|stdClass**:    Retorna un objeto que contiene los datos de retorno, incluyendo el nombre de la sección de retorno y el ID de retorno.

### Explicación Detallada

1. **Obtención de la sección de retorno**:
   - Se llama al método `seccion_retorno` para obtener el nombre de la sección de retorno.
   - Si se produce algún error durante esta operación, se retorna un mensaje de error.

2. **Obtención del ID de retorno**:
   - Se llama al método `id_retorno` para obtener el ID de retorno.
   - Si se produce algún error durante esta operación, se retorna un mensaje de error.

3. **Retorno**:
   - Si se obtienen los datos de retorno correctamente, se retorna un objeto stdClass que contiene la sección de retorno y el ID de retorno.
   - Si se produce algún error durante el proceso, se retorna un mensaje de error.


### Ejemplos
```php
// Ejemplo: Obtener los datos de retorno
$data_retorno = $objeto->data_retorno();

if (is_object($data_retorno)) {
    echo "Sección de retorno: " . $data_retorno->seccion_retorno;
    echo "ID de retorno: " . $data_retorno->id_retorno;
} else {
    echo "Error: " . $data_retorno->mensaje;
}


```

### Código de la Función
```php
private function data_retorno(): array|stdClass
    {
        $seccion_retorno = $this->seccion_retorno();
        if(errores::$error){
            return $this->errores->error(mensaje: 'Error al obtener seccion retorno', data: $seccion_retorno);
        }

        $id_retorno = $this->id_retorno();
        if(errores::$error){
            return $this->errores->error(mensaje: 'Error al obtener id retorno', data: $id_retorno);
        }
        $data = new stdClass();
        $data->seccion_retorno = $seccion_retorno;
        $data->id_retorno = $id_retorno;

        return $data;
    }
```