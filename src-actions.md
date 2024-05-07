## Documentación de la función `siguiente_view`

**Ubicación del archivo:** `src/actions.php`

**Visibilidad:** Privado

**Firma de la función:**

**Descripción:** La función siguiente_view está diseñada para controlar la navegación entre vistas en la aplicación. Basándose en la interacción del usuario, determina y proporciona el nombre de la vista o página a la que el usuario debe ser dirigido a continuación.

**Parámetros:**

***$siguiente_view*** (string, opcional): Nombre de la vista a la que se dirigirá al usuario. Valor predeterminado es 'modifica'.

**Comportamiento de la Función:**

La función siguiente_view verifica qué botón del formulario ha sido presionado por el usuario:

1.- Si el botón 'guarda_otro' ha sido presionado, la función ajusta $siguiente_view a 'alta'.

2.- Si el botón 'btn_action_next' ha sido presionado, la función ajusta $siguiente_view al valor de 'btn_action_next'.

3.- Si ningún botón ha sido presionado, la función deja $siguiente_view con su valor predeterminado 'modifica'.

**Valor de Retorno:**

La función devuelve $siguiente_view, que es una cadena que representa el nombre de la vista a la que debe ser dirigido el usuario.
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

$siguiente_view = $this->siguiente_view(siguiente_view: $siguiente_view);
if(errores::$error){
    return $this->error->error(mensaje: 'Error al obtener siguiente view', data: $siguiente_view);
}
//out = 'modifica'
```

