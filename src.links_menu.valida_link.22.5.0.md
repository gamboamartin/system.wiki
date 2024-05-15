## valida_link

Esta función valida si los valores de acción y sección no están vacíos. Verifica que tanto la acción como la sección no estén vacías y devuelve verdadero si ambas condiciones se cumplen. En caso contrario, devuelve un mensaje de error indicando qué valor está vacío.

### Signatura

```php
private function valida_link(string $accion, string $seccion): true|array

```
### Parámetros
- **$accion:** (string) Acción a validar.
- **$seccion:** (string) Sección a validar..

### Retorna
- **true**: Si tanto la acción como la sección no están vacías.
  
- **array**:  Un array con un mensaje de error si uno de los valores está vacío.



### Explicación Detallada

Elimina los espacios en blanco al inicio y al final de las cadenas de acción y sección.

Verifica si la acción está vacía y devuelve un mensaje de error si lo está.

Verifica si la sección está vacía y devuelve un mensaje de error si lo está.

Retorna verdadero si tanto la acción como la sección no están vacías.

### Ejemplos
```php
<?php
// Instancia de la clase que contiene la función valida_link
$validador = new Validador();

// Acción y sección a validar
$accion = "alta";
$seccion = "contrato";

// Llamada a la función valida_link para validar la acción y la sección
$resultado = $validador->valida_link($accion, $seccion);

if ($resultado === true) {
    echo "Los valores de acción y sección son válidos.";
} else {
    echo "Error: " . $resultado['mensaje'];
}
?>

```

### Código de la Función
```php
private function valida_link(string $accion, string $seccion): true|array
    {
        $accion = trim($accion);
        if($accion === ''){
            return $this->error->error(mensaje: 'Error al accion esta vacia', data: $accion, es_final: true);
        }
        $seccion = trim($seccion);
        if($seccion === ''){
            return $this->error->error(mensaje: 'Error al $seccion esta vacia', data: $seccion, es_final: true);
        }
        return true;

    }
```