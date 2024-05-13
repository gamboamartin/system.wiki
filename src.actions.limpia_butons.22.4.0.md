## limpia_butons

Este método se utiliza para limpiar las variables relacionadas con los botones de acción de un formulario después de procesar las acciones correspondientes.


### Signatura

```php

private function limpia_butons(): array
```
### Parámetros
**Sin parametros**


### Retorna
* **array**:   Retorna un array que contiene las variables del formulario limpiadas de las variables relacionadas con los botones de acción.

### Explicación Detallada

1. **Limpieza de variables de botones de acción**:
   - Se verifica si se ha enviado el formulario con la opción 'guarda'. Si es así, se elimina la variable 'guarda' del array $_POST utilizando la función unset().
   - Se verifica si se ha enviado el formulario con la opción 'guarda_otro'. Si es así, se elimina la variable 'guarda_otro' del array $_POST utilizando la función unset().
   - Se verifica si se ha enviado el formulario con la opción 'btn_action_next'. Si es así, se elimina la variable 'btn_action_next' del array $_POST utilizando la función unset().

2. **Retorno**:
   - Se retorna el array $_POST después de eliminar las variables relacionadas con los botones de acción.

### Ejemplos
```php
// Ejemplo: Limpiar las variables de botones de acción después de procesar un formulario
$variables_limpias = $objeto->limpia_butons();

echo "Variables limpias del formulario:";
print_r($variables_limpias);

```

### Código de la Función
```php
private function limpia_butons(): array
    {
        if(isset($_POST['guarda'])){
            unset($_POST['guarda']);
        }
        if(isset($_POST['guarda_otro'])){
            unset($_POST['guarda_otro']);
        }
        if(isset($_POST['btn_action_next'])){
            unset($_POST['btn_action_next']);
        }
        return $_POST;
    }
```