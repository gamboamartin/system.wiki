## key_parent_id

Esta función recibe un objeto de tipo `modelo` como parámetro y devuelve el nombre de la tabla seguido por `'_id'`. Retorna este valor si el nombre de la tabla del modelo proporcionado no está vacío, o un mensaje de error si está vacío.


### Signatura

```php
private function key_parent_id(modelo $model_parent): string|array
```
### Parámetros
**$model_parent** (modelo): El objeto de tipo `modelo` del cual se obtendrá el nombre de la tabla.


### Retorna
* **string|array**:   El nombre de la clave primaria de la tabla correspondiente si el parámetro proporcionado es válido, o un mensaje de error si el nombre de la tabla está vacío.

### Explicación Detallada

1. **Obtención del nombre de la tabla**:
   - Se utiliza la propiedad `$tabla` del objeto `$model_parent` para obtener el nombre de la tabla asociada.

2. **Validación del nombre de la tabla**:
   - Se utiliza la función `trim()` para eliminar espacios en blanco alrededor del nombre de la tabla.
   - Se verifica si el nombre de la tabla está vacío. Si lo está, se devuelve un mensaje de error utilizando el objeto `error`.

3. **Retorno**:
   - Si el nombre de la tabla no está vacío, se retorna el nombre de la tabla seguido por `'_id'`.
   - En caso de que el nombre de la tabla esté vacío, se retorna un mensaje de error indicando que la tabla del modelo está vacía.


### Ejemplos
```php
// Ejemplo 1: Nombre de tabla válido
$modelo1 = new Modelo();
$modelo1->tabla = 'mi_tabla';
$resultado1 = key_parent_id($modelo1);

echo "El nombre de la clave primaria es: $resultado1";

// Ejemplo 2: Nombre de tabla vacío
$modelo2 = new Modelo();
$modelo2->tabla = '';
$resultado2 = key_parent_id($modelo2);

echo "Mensaje de error:";
print_r($resultado2);

```

### Código de la Función
```php
private function key_parent_id(modelo $model_parent): string|array
    {
        $tabla = trim($model_parent->tabla);
        if($tabla === ''){
            return $this->error->error(mensaje: 'Error la tabla del modelo esta vacia',data:  $tabla, es_final: true);
        }
        return $tabla.'_id';
    }
```