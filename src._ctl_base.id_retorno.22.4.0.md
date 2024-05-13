## id_retorno

Este método se utiliza para obtener el ID de retorno, que por defecto es -1, pero puede ser modificado mediante el envío de datos POST.




### Signatura

```php

private function id_retorno(): int

```
### Parámetros
**Sin parametros**


### Retorna
* **int**:    Retorna el ID de retorno, que es -1 por defecto o el valor proporcionado a través de datos POST.

### Explicación Detallada

1. **Obtención del ID de retorno**:
   - Se asigna el valor -1 a la variable `$id_retorno` por defecto.
   - Se verifica si se ha enviado un valor para la variable 'id_retorno' a través de datos POST. Si se ha enviado, se asigna ese valor a la variable `$id_retorno` y se elimina la variable 'id_retorno' del array $_POST.

2. **Retorno**:
   - Se retorna el ID de retorno, que puede ser -1 por defecto o el valor proporcionado a través de datos POST.


### Ejemplos
```php
// Ejemplo: Obtener el ID de retorno
$id_retorno = $objeto->id_retorno();

echo "El ID de retorno es: $id_retorno";


```

### Código de la Función
```php
private function id_retorno(): int
    {
        $id_retorno = -1;
        if(isset($_POST['id_retorno'])){
            $id_retorno = $_POST['id_retorno'];
            unset($_POST['id_retorno']);
        }
        return $id_retorno;
    }
```