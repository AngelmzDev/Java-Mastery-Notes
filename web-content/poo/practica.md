# Práctica autónoma de POO

**Procedencia:** actividades propias basadas en los ejercicios Banco, Coche, Colegio y Biblioteca. No se atribuyen al profesor.

## 1. Biblioteca desde cero

Crea Biblioteca, Socio, Libro y Prestamo. Registra dos socios y cuatro libros. El controlador debe impedir que un socio o un libro tenga dos préstamos activos. Finaliza los préstamos, conserva el histórico y acumula las multas. Muestra todos los préstamos y los activos.

Antes de escribir Java, dibuja el diagrama y escribe en español las operaciones de cada método. No consultes la solución hasta intentar cada bloque.

<details>
<summary>Pistas progresivas</summary>

- ¿Qué colección necesita cada clase?
- ¿Qué búsqueda devuelve un objeto y cuál devuelve un boolean?
- ¿Qué método recibe los datos y qué constructor los almacena?
- ¿Qué atributo debe cambiar al finalizar un préstamo?
- ¿Cómo evitas calcular dos veces una multa aleatoria?

</details>

## Casos de prueba

| Caso | Resultado esperado |
|---|---|
| Socio inexistente | No se añade préstamo |
| Libro inexistente | No se añade préstamo |
| Socio ocupado | Se rechaza un segundo préstamo |
| Libro ocupado | Se rechaza un segundo préstamo |
| Retraso 0 | Multa 0 |
| Retrasos 1 y 10 | Primer intervalo |
| Retraso 11 | Segundo intervalo |
| Finalizar dos veces | No cobrar dos veces |
| Listar histórico después de devolver | Conserva el préstamo finalizado |

## 2. Colegio y copias

Matricula una asignatura del catálogo a dos alumnos. Impide duplicados. Califica al primero y comprueba que la nota del segundo no cambia. Explica cómo se encuentran los objetos y por qué las instancias matriculadas deben ser independientes.

## 3. Simulación sin ayuda: alquiler de bicicletas

Diseña un gestor de clientes, bicicletas y alquileres. Un cliente y una bicicleta no pueden tener dos alquileres activos. Registra clientes y bicicletas; abre y cierra alquileres y muestra el histórico. Usa métodos auxiliares, colecciones y un identificador de bicicleta único. Decide qué clase calcula el coste según los días. No añadas un menú hasta que las operaciones funcionen.

<details>
<summary>Solución razonada: esquema para comprobar después</summary>

El controlador mantiene las tres listas y recupera las referencias del cliente y bicicleta. Comprueba existencia y disponibilidad antes de construir el alquiler. El modelo Alquiler mantiene el estado, los días y el método de cálculo. Al cerrar, el controlador cambia el estado, calcula una vez y suma al acumulador. Main solo prepara datos y solicita operaciones.

</details>

[Volver a Biblioteca](biblioteca.md) · [Búsquedas](busquedas-y-validaciones.md).
