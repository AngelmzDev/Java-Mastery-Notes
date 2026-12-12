# Buscar, comprobar y recorrer objetos

**Fuente de estudio:** Colegio y Biblioteca. Fragmentos adaptados con fines didácticos.

Inicializar una colección y registrar sus elementos son operaciones distintas.

```java
private ArrayList<Socio> socios = new ArrayList<>();
```

Crear un socio con new no lo añade a socios. Regístralo antes de buscarlo.

```java
private Socio estaSocio(String dni) {
    return socios.stream()
        .filter(s -> s.getDni().equalsIgnoreCase(dni))
        .findFirst().orElse(null);
}
```

| Operación | Resultado |
|---|---|
| filter | Stream con elementos que cumplen |
| findFirst / findAny | Optional de un elemento |
| orElse(null) | Objeto encontrado o null |
| anyMatch | boolean |
| forEach | Ejecuta una acción por elemento |

```java
boolean ocupado = prestamos.stream().anyMatch(p ->
    p.isActivo() && p.getSocio().getDni().equalsIgnoreCase(dni));
```

Al registrar un préstamo, guarda los objetos encontrados para poder utilizarlos. Comprueba primero que no son null; después comprueba que ni el socio ni el libro están ocupados.

Una referencia a método no lleva paréntesis: `Prestamo::isActivo`. Si mostrarDatos devuelve String, imprimirlo requiere una acción adicional:

```java
prestamos.forEach(p -> System.out.println(p.mostrarDatos()));
```

Invocar solamente mostrarDatos con forEach descarta el resultado si no se imprime dentro del método.

[Streams](../colecciones/streams.md) · [Ejercicio Biblioteca](biblioteca.md).
