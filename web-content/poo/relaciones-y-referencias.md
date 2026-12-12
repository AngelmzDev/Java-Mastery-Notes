# Relaciones, referencias y copias

**Fuente de estudio:** días 12 y 13. Esquemas y muestras didácticos.

Un préstamo contiene referencias a un socio y un libro. No necesita duplicar sus datos. Un colegio gestiona alumnos, profesores y un catálogo de asignaturas; cada alumno conserva su propia lista.

| Relación | Qué se conserva |
|---|---|
| Biblioteca a préstamos | Lista de referencias |
| Préstamo a socio y libro | Referencias a los objetos encontrados |
| Alumno a asignaturas | Lista propia de asignaturas matriculadas |

Crear una lista nueva no copia automáticamente sus elementos. Asignar una referencia tampoco crea una instancia nueva.

```java
Asignatura a = asignaturaEncontrada;
```

Si dos alumnos reciben la misma instancia de Asignatura y esta guarda la nota, cambiar esa nota afecta a los dos. En el diseño del ejercicio Colegio se necesita una instancia independiente para la asignatura matriculada, inicializada con los datos del catálogo. La lista del catálogo no debe sufrir cambios en las notas de los alumnos.

## Comprueba tu comprensión

Dibuja dos alumnos que referencian la misma asignatura. Después dibuja dos instancias con igual identificador y notas independientes. Explica qué ocurre al cambiar la nota del primero.

[Apuntes del día 13](../clases/apuntes/dia-13.md) · [Biblioteca](biblioteca.md).
