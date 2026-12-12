# Clases, constructores y encapsulación

**Fuente de estudio:** días 11 y 12. Ejemplo didáctico propio.

Una clase describe datos y comportamiento. Un objeto es una instancia; una variable de referencia permite localizarla. El constructor inicializa esa instancia y no declara tipo de retorno.

```java
class Coche {
    private String marca;
    private int velocidad;

    public Coche() {}
    public Coche(String marca) {
        this.marca = marca;
    }
    public int getVelocidad() {
        return velocidad;
    }
    public void acelerar(int incremento) {
        velocidad += incremento;
    }
}
```

| Elemento | Función |
|---|---|
| Atributo | Conserva el estado del objeto |
| Parámetro | Recibe un dato durante una llamada |
| this | Referencia a la instancia actual |
| Getter | Devuelve un valor |
| Setter | Modifica un atributo |
| Constructor | Inicializa una instancia |

La sobrecarga exige listas de parámetros distintas; cambiar solo el nombre de un parámetro no modifica la firma. Los atributos sin inicialización explícita reciben valores por defecto, pero las variables locales deben inicializarse antes de usarse.

## Práctica de razonamiento

Predice la velocidad de dos coches independientes si aceleras únicamente el primero. Explica por qué el Main llama al método en lugar de modificar directamente el atributo privado.

[Apuntes del día 11](../clases/apuntes/dia-11.md) · [Día 12](../clases/apuntes/dia-12.md).
