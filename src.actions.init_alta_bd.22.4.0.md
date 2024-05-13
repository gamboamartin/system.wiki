## init_alta_bd

Este método se utiliza para inicializar un proceso de alta en la base de datos. Limpia las variables relacionadas con los botones de acción del formulario y determina la vista siguiente a mostrar.


### Signatura

```php

final public function init_alta_bd(string $siguiente_view = 'modifica'): array|string
```
### Parámetros
**$siguiente_view** (string): (Opcional) El nombre de la vista siguiente por defecto es 'modifica'.


### Retorna
* **array|string**:   Retorna el nombre de la vista siguiente a mostrar o un mensaje de error si ocurre algún problema durante el proceso.

### Explicación Detallada

1. **Determinación de la vista siguiente**:
   - Se llama al método `siguiente_view` para obtener el nombre de la vista siguiente. Si se produce algún error durante esta operación, se retorna un mensaje de error.

2. **Limpieza de variables de botones de acción**:
   - Se llama al método `limpia_butons` para limpiar las variables relacionadas con los botones de acción del formulario. Si se produce algún error durante esta operación, se retorna un mensaje de error.

3. **Retorno**:
   - Si el proceso se completa con éxito, se retorna el nombre de la vista siguiente a mostrar.
   - Si se detecta algún error durante el proceso, se retorna un mensaje de error.


### Ejemplos
```php
// Ejemplo: Inicialización del proceso de alta en la base de datos
$siguiente_view = $objeto->init_alta_bd();

if (is_string($siguiente_view)) {
    echo "La vista siguiente es: $siguiente_view";
} else {
    echo "Error: " . $siguiente_view->mensaje;
}

```

### Código de la Función
```php
final public function init_alta_bd(string $siguiente_view = 'modifica'): array|string
    {
        $siguiente_view = $this->siguiente_view(siguiente_view: $siguiente_view);
        if(errores::$error){
            return $this->error->error(mensaje: 'Error al obtener siguiente view', data: $siguiente_view);
        }
        $limpia_button = $this->limpia_butons();
        if(errores::$error){
            return $this->error->error(mensaje: 'Error al limpiar botones', data: $limpia_button);
        }
        return $siguiente_view;
    }
```