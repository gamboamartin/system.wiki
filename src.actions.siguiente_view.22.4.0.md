## siguiente_view

Este método se utiliza para determinar la vista siguiente a mostrar en función de las acciones realizadas por el usuario en un formulario.


### Signatura

```php

private function siguiente_view(string $siguiente_view = 'modifica'): string

```
### Parámetros
**$siguiente_view** (string): (Opcional) El nombre de la vista siguiente por defecto es 'modifica'.


### Retorna
* **string**:   Retorna el nombre de la vista siguiente a mostrar.

### Explicación Detallada

1. **Determinación de la vista siguiente**:
   - Se verifica si se ha enviado el formulario con la opción 'guarda_otro' activada. En este caso, se establece la vista siguiente como 'alta'.
   - Si no se ha seleccionado 'guarda_otro', se verifica si se ha enviado el formulario con la opción 'btn_action_next' activada. En este caso, se establece la vista siguiente según el valor proporcionado en 'btn_action_next'.
   - Si ninguna de las condiciones anteriores se cumple, se mantiene la vista siguiente por defecto, que es 'modifica'.

### Ejemplos
```php
// Ejemplo: Determinar la vista siguiente a mostrar
$siguiente_view = $objeto->siguiente_view();

echo "Vista siguiente a mostrar: $siguiente_view";

```

### Código de la Función
```php
private function siguiente_view(string $siguiente_view = 'modifica'): string
    {

        if(isset($_POST['guarda_otro'])){
            $siguiente_view = 'alta';
        }
        elseif (isset($_POST['btn_action_next'])){
            $siguiente_view = (string)$_POST['btn_action_next'];
        }
        return $siguiente_view;
    }
```