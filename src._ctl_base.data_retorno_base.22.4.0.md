## data_retorno_base

Este método, protegido y final, se utiliza para obtener los datos de retorno base, que incluyen la sección de retorno, el ID de retorno y la vista siguiente. 



### Signatura

```php

final protected function data_retorno_base(): array|stdClass
```
### Parámetros
**Sin parametros**


### Retorna
* **array|stdClass**:    Retorna un objeto que contiene los datos de retorno base, incluyendo la sección de retorno, el ID de retorno y la vista siguiente.

### Explicación Detallada

1. **Obtención de la vista siguiente**:
   - Se instancia un nuevo objeto de la clase `actions` y se llama a su método `init_alta_bd` para inicializar un proceso de alta en la base de datos y obtener la vista siguiente.
   - Si se produce algún error durante esta operación, se retorna un mensaje de error.

2. **Obtención de los datos de retorno**:
   - Se llama al método `data_retorno` para obtener la sección de retorno y el ID de retorno.
   - Si se produce algún error durante esta operación, se retorna un mensaje de error.

3. **Asignación de la vista siguiente**:
   - Se asigna la vista siguiente obtenida al objeto de datos de retorno.

4. **Retorno**:
   - Si se obtienen los datos de retorno base correctamente, se retorna un objeto stdClass que contiene la sección de retorno, el ID de retorno y la vista siguiente.
   - Si se produce algún error durante el proceso, se retorna un mensaje de error.

### Ejemplos
```php
// Ejemplo: Obtener los datos de retorno base
$data_retorno_base = $objeto->data_retorno_base();

if (is_object($data_retorno_base)) {
    echo "Sección de retorno: " . $data_retorno_base->seccion_retorno;
    echo "ID de retorno: " . $data_retorno_base->id_retorno;
    echo "Vista siguiente: " . $data_retorno_base->siguiente_view;
} else {
    echo "Error: " . $data_retorno_base->mensaje;
}


```

### Código de la Función
```php
final protected function data_retorno_base(): array|stdClass
    {
        $siguiente_view = (new actions())->init_alta_bd();
        if(errores::$error){
            return $this->errores->error(mensaje: 'Error al obtener siguiente view', data: $siguiente_view);
        }

        $data_retorno = $this->data_retorno();
        if(errores::$error){
            return $this->errores->error(mensaje: 'Error al obtener datos de retorno', data: $data_retorno);
        }
        $data_retorno->siguiente_view = $siguiente_view;
        return $data_retorno;
    }
```