## seccion_retorno

Este método se utiliza para obtener el nombre de la sección de retorno, que es el nombre de la tabla por defecto, pero puede ser modificado mediante el envío de datos POST.



### Signatura

```php

private function seccion_retorno():string

```
### Parámetros
**Sin parametros**


### Retorna
* **string**:   Retorna el nombre de la sección de retorno, que es el nombre de la tabla por defecto o el nombre proporcionado a través de datos POST.

### Explicación Detallada

1. **Obtención del nombre de la sección de retorno**:
   - Se asigna el nombre de la tabla (`$this->tabla`) a la variable `$seccion_retorno` por defecto.
   - Se verifica si se ha enviado un valor para la variable 'seccion_retorno' a través de datos POST. Si se ha enviado, se asigna ese valor a la variable `$seccion_retorno` y se elimina la variable 'seccion_retorno' del array $_POST.

2. **Retorno**:
   - Se retorna el nombre de la sección de retorno, que puede ser el nombre de la tabla por defecto o el nombre proporcionado a través de datos POST.

### Ejemplos
```php
// Ejemplo: Obtener el nombre de la sección de retorno
$seccion_retorno = $objeto->seccion_retorno();

echo "La sección de retorno es: $seccion_retorno";

```

### Código de la Función
```php
private function seccion_retorno():string{
        $seccion_retorno = $this->tabla;
        if(isset($_POST['seccion_retorno'])){
            $seccion_retorno = $_POST['seccion_retorno'];
            unset($_POST['seccion_retorno']);
        }
        return $seccion_retorno;
    }
```