## model_parent

Esta función recibe un parámetro `$parent`, que puede ser un objeto de tipo `modelo` o un arreglo que contiene el índice `model_parent` que hace referencia a un objeto de tipo `modelo`. Retorna el objeto `modelo` correspondiente si el parámetro proporcionado es válido, o un mensaje de error si no cumple con las condiciones especificadas.


### Signatura

```php
private function model_parent(array|modelo $parent): modelo|array
```
### Parámetros
**$parent** (modelo|array): El objeto `modelo` o un arreglo que contiene el índice `model_parent` que hace referencia a un objeto `modelo`.


### Retorna
* **modelo|array**:   El objeto `modelo` correspondiente si el parámetro proporcionado es válido, o un mensaje de error si no cumple con las condiciones especificadas.



### Explicación Detallada

1. **Asignación del valor del parámetro**:
   - Se asigna el valor del parámetro `$parent` a la variable `$model_parent` para su posterior procesamiento.

2. **Verificación del tipo de parámetro**:
   - Se verifica si `$parent` es un arreglo y si contiene el índice `'model_parent'`.
   - Si estas condiciones se cumplen, se verifica si el valor de `'model_parent'` es un objeto de tipo `modelo`. Si no lo es, se devuelve un mensaje de error indicando que `'model_parent'` no es del tipo esperado.

3. **Asignación del valor del objeto `modelo`**:
   - Si `$parent` es un arreglo y contiene `'model_parent'`, se asigna el valor de `'model_parent'` a la variable `$model_parent`.

4. **Verificación del tipo de resultado**:
   - Se verifica si `$model_parent` es un objeto de tipo `modelo`. Si no lo es, se devuelve un mensaje de error indicando que el resultado no es del tipo esperado.

5. **Retorno**:
   - Si el parámetro proporcionado es válido y el resultado es un objeto de tipo `modelo`, se retorna el objeto `modelo`.
   - En caso de que el parámetro no cumpla con las condiciones especificadas o el resultado no sea del tipo esperado, se retorna un mensaje de error indicando la naturaleza del problema.


### Ejemplos
```php
// Ejemplo 1: Parámetro válido (modelo)
$modelo1 = new Modelo();
$resultado1 = model_parent($modelo1);

echo "El resultado es un modelo válido:";
print_r($resultado1);

// Ejemplo 2: Parámetro válido (arreglo con 'model_parent')
$arreglo2 = ['model_parent' => new Modelo()];
$resultado2 = model_parent($arreglo2);

echo "El resultado es un modelo válido obtenido de un arreglo:";
print_r($resultado2);

// Ejemplo 3: Parámetro inválido (arreglo sin 'model_parent')
$arreglo3 = ['otro_modelo' => new OtroModelo()];
$resultado3 = model_parent($arreglo3);

echo "Mensaje de error:";
print_r($resultado3);

```

### Código de la Función
```php
private function model_parent(array|modelo $parent): modelo|array
    {
        $model_parent = $parent;
        if(is_array($parent) && isset($parent['model_parent'])){

            if(!is_object($parent['model_parent'])){
                return $this->error->error(mensaje: 'Error el model_parent no es de tipo modelo',data:  $parent,
                    es_final: true);
            }

            $model_parent = $parent['model_parent'];
        }

        if(!is_object($model_parent)){
            return $this->error->error(mensaje: 'Error el resultado no es de tipo modelo',data:  $model_parent,
                es_final: true);
        }

        return $model_parent;
    }
```