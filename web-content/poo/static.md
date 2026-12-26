# Static e identificadores

**Fuente de estudio:** apunte de static y Biblioteca. Ejemplo adaptado.

Un atributo de instancia tiene un valor por objeto. Un atributo static tiene un valor compartido por la clase.

```java
class Libro {
    private static int cantidadLibros;
    private int codigoLibro;
    public Libro() {
        cantidadLibros++;
        this.codigoLibro = cantidadLibros;
    }
    public int getCodigoLibro() {
        return codigoLibro;
    }
}
```

Cada instancia recibe el valor del contador en el momento de crearse. Incrementar solamente codigoLibro dentro del constructor produciría el mismo identificador inicial en todos los objetos.

Un método estático se invoca mediante la clase y no dispone de this. Una factoría estática puede construir y devolver un objeto. Consulta el apunte para el ejemplo de Elemento y el bloque de inicialización estática. serialVersionUID solo se menciona como contenido posterior.

## Práctica de razonamiento

Predice los códigos de tres libros nuevos y el valor final del contador. Repite el razonamiento si sustituyes la asignación por codigoLibro++.

[Apuntes completos](apuntes-static-biblioteca.md).
