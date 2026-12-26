# Día 13 — Proyecto Colegio: matricular, expulsar, despedir y calificar

> **Procedencia:** apunte derivado aportado al proyecto; no es una transcripción original. Los ejemplos, reconstrucciones y ampliaciones conservan las advertencias de la fuente.

> **Cómo leer estos apuntes.** Reconstruyen la clase, no la resumen. Lo que no lleva marca es lo que dijo el profesor. Las marcas indican lo que añade o duda quien redactó:
> - ⚙️ **Reconstruido**: texto o código completado a partir de lo dicho; no es literal.
> - ❓ **Dudoso**: la transcripción no deja claro qué se dijo.
> - ⚠️ **Posible error / imprecisión**: algo que puede estar mal dicho o mal oído.
> - 🕒 `[mm:ss]` = minuto del audio, para comprobarlo en la grabación.
>
> **Ampliación fuera de clase:** la parte final, "Ampliación: la clase `enum`", **no sale de la grabación**. La he añadido a petición tuya y está explicada desde la teoría general de Java.
>
> **El código de abajo no se ha compilado** (no hay JDK en el equipo de redacción). Pruébalo antes de fiarte de él.

---

### 0. Glosario de la clase (nombres que aparecen)

| Término | Qué es en el proyecto |
|---|---|
| `Colegio` / `controller` | Clase que contiene las listas de asignaturas, alumnos y profesores y los métodos públicos de gestión. ❓ El profesor dice "colegio" y "controller" casi como sinónimos (🕒 04:10, 04:16). |
| `Alumno` | Nombre, DNI y **su propia lista de asignaturas**. |
| `Profesor` | Tiene DNI y salario. Se le pide `calificar`. |
| `Asignatura` | Identificador, nombre y calificación. |
| catálogo | La lista de asignaturas del colegio. El profesor la llama el "**maestro**" (🕒 31:36). |
| `asignaturaEncontrada`, `alumnoEncontrado`, `profesorEncontrado` | Variables donde se guarda el resultado de buscar por DNI o identificador. |
| `estaAlumno(dni)`, `estaProfesor(dni)` | Métodos de búsqueda: devuelven el objeto o `null`. ⚙️ Los nombres exactos se oyen como "está alumno / está profesor" (🕒 03:36, 15:30). |

---

### 1. Qué se vio y en qué orden (control de cobertura)

| # | Tema | 🕒 | En los apuntes |
|---|---|---|---|
| 1 | Repaso: variable intermedia al matricular y renombrarla `asignaturaEncontrada` | 00:00 | §2 |
| 2 | Matricular: prueba con varios alumnos; matrícula por defecto en las 2 primeras | 01:17 | §3 |
| 3 | `mostrarInfoAlumno` público y por qué se llama desde el controller | 03:00 | §4 |
| 4 | Evitar matricular dos veces: `alumnoMatriculado` con lambda y `Optional` | 06:30 | §5 |
| 5 | Métodos que faltaban: expulsar alumno, despedir profesor | 12:31 | §6 |
| 6 | `calificar`: dónde va, nota aleatoria, salario del profesor | 16:42 | §7 |
| 7 | Prueba con 2 alumnos y problema de notas repetidas | 22:46 | §8 |
| 8 | Explicación en pizarra: referencia compartida y copia | 27:41 | §8 |
| 9 | Dinámica de grupos y entrega del diagrama (día 17) | 31:54 | §9 |
| 10 | Charla ajena a la clase (videojuegos, trabajo, WhatsApp) | 32:54-34:16 | Omitido |

---

### 2. Repaso: la asignatura asignada es una variable intermedia 🕒 00:00-01:05

- Al matricular, se busca el alumno, se coge **su conjunto de asignaturas** y se le añade la asignatura encontrada.
- Idea importante: el viernes anterior, la misma asignatura se ponía en varios alumnos y, **si se cambiaba la nota en una, cambiaba en todas**.
- Ahora no se asigna "la asignatura que está en la lista", sino **una variable distinta**: "otro espacio de memoria diferente" donde cada alumno puede trabajar.
- Una alumna propuso cambiar el nombre de la variable porque confunde; se renombra a **`asignaturaEncontrada`**.

---

### 3. Matricular en el colegio 🕒 01:17-02:57

Prueba descrita en el `main`: se crean dos asignaturas más (identificadores 3 y 4, además de IP y FOL, que ya estaban), dos alumnos y dos profesores, se inscriben y se registran las asignaturas.

- Matricular un alumno requiere un **DNI que exista** en el colegio.
- **Todo alumno nuevo queda matriculado por defecto en las dos primeras asignaturas** (FOL e IP). Por eso un alumno recién creado muestra FOL e IP aunque no se le haya matriculado (🕒 06:14-06:20).
- Ejemplo: matricular al alumno `1234A` en la asignatura 3 (programación) → ve IP, FOL y programación.
- Error que apareció: el alumno salía matriculado **dos veces** porque la matrícula por defecto ya se hacía al inscribirlo y estaba repetida. Solución: quitar la línea sobrante (🕒 05:47-05:52).

---

### 4. `mostrarInfoAlumno` 🕒 03:00-06:20

- `buscarAlumno` es **privado**: no se puede llamar desde fuera. Por eso se crea un método **público** que no devuelve nada.
- Recibe un DNI, lo busca y: si el resultado **no es `null`** muestra los datos; si no, dice que el alumno no está en el colegio.
- Regla que se repite en la clase: **el `main` nunca llama a las funciones de alumno o profesor; todo pasa por el controller** (🕒 04:10-04:16).
- Prueba: DNI `1234C` (no existe) → "no está en el colegio"; `123A` → Alumno A con FOL, IP y programación; `123B` → solo FOL e IP.

```java
// ⚙️ Reconstruido, no verificado
public void mostrarInfoAlumno(String dni) {
    Alumno alumnoEncontrado = estaAlumno(dni);
    if (alumnoEncontrado != null) {
        alumnoEncontrado.mostrarDatos();
    } else {
        System.out.println("El alumno no está en el colegio");
    }
}
```

---

### 5. Evitar matricular dos veces: `alumnoMatriculado` 🕒 06:30-12:28

Propuesta de una alumna: que no se matricule si **el alumno ya tiene esa asignatura**.

- Se hace en **un método separado, privado, que devuelve `boolean`** (quiere saber si está o no está).
- Parámetros: el profesor empieza pidiendo `String` (DNI) y `int` (identificador), pero comenta que **no hace falta el DNI**: basta pasar el `Alumno` (y luego dice que sería más cómodo pasar la asignatura).
- Se hace con **lambda y stream** "para que veamos la lambda"; con un `for each` también se podría:
  1. Coger la lista de asignaturas del alumno.
  2. **Quedarse con una copia** para no modificar la original.
  3. `filter`: el elemento (`item`) cuyo **identificador** es igual al buscado.
  4. `findFirst` o `findAny`: "dame cualquiera" (aquí solo habrá uno).
  5. El resultado es un **`Optional<Asignatura>`**, porque puede que no haya asignatura.
  6. Devolver `isPresent()` (o `isEmpty()`): `true` si la encontró, `false` si no.
- Se podría haber devuelto directamente `...isPresent()` sin la variable intermedia (🕒 09:49).
- ⚠️ El profesor dice primero "su DNI es igual al DNI" en el filtro y se corrige: es el **identificador** de la asignatura.

```java
// ⚙️ Reconstruido, no verificado
private boolean alumnoMatriculado(Alumno alumno, int identificador) {
    List<Asignatura> copia = new ArrayList<>(alumno.getAsignaturas());
    Optional<Asignatura> asignatura = copia.stream()
            .filter(item -> item.getIdentificador() == identificador)
            .findFirst();
    return asignatura.isPresent();
}
```

En el método de matricular (🕒 10:00-11:48):

1. Con el DNI se saca el alumno; con el identificador, la asignatura.
2. Se comprueba que ambos existen (el alumno está en el colegio; la asignatura está en el catálogo).
3. Si `alumnoMatriculado` es `true` → ya está matriculado. Si es `false` → se matricula e imprime "Matriculado correctamente".

Prueba (🕒 11:51-12:28): matricular en la 3 → correcto; repetir la 3 → avisa de que ya la tiene; matricular en la 4 → correcto; repetir 3 o 4 → avisa.

---

### 6. Expulsar alumno y despedir profesor 🕒 12:31-16:42

Métodos que el profesor repasa mirando la foto del diagrama: sacar notas del alumno (hecho), mostrar info (hecho), **contratar profesor** (hecho), **expulsar alumno**, **despedir profesor**, y **calificar** ("el principal").

**`expulsarAlumno(dni)`** (`public void`):
1. Necesita el DNI del alumno y buscarlo.
2. Si `alumnoEncontrado != null`, está en la lista → se **elimina de la lista de alumnos con `remove`** pasando el objeto encontrado.
3. Si no, avisa "alumno no encontrado"; si sí, imprime "alumno expulsado".

- Alguien propuso "ponerlo a `nulo`"; el profesor lo descarta porque lo que hay que quitar es el elemento **de la lista del colegio** (🕒 14:00-14:10). ❓ Este tramo está muy cortado en la transcripción.
- Qué se borra y qué no (aclaración a una pregunta de un alumno, 🕒 14:37-14:58): al expulsar se borra el alumno del colegio; **sus asignaturas siguen en el catálogo**.

**`despedirProfesor(dni)`**: igual, pero con la lista de profesores. "Profesor despedido" si estaba; "el profesor no está en el colegio" si no.

**Pregunta de un alumno** (🕒 16:07-16:41): ¿se puede hacer `profesores.remove()` sin poner nada entre paréntesis? Respuesta: hay que indicar qué se quita; **la única opción sin indicarlo es `clear()`, que elimina todos los elementos de la lista**.

```java
// ⚙️ Reconstruido, no verificado
public void expulsarAlumno(String dni) {
    Alumno alumnoEncontrado = estaAlumno(dni);
    if (alumnoEncontrado != null) {
        alumnos.remove(alumnoEncontrado);
        System.out.println("Alumno expulsado");
    } else {
        System.out.println("Alumno no encontrado");
    }
}

public void despedirProfesor(String dni) {
    Profesor profesorEncontrado = estaProfesor(dni);
    if (profesorEncontrado != null) {
        profesores.remove(profesorEncontrado);
        System.out.println("Profesor despedido");
    } else {
        System.out.println("El profesor no está en el colegio");
    }
}
```

---

### 7. `calificar` 🕒 16:42-22:46

**Qué necesita:** el DNI del profesor y el DNI del alumno (la asignatura no se pide: "ponemos random en todas").

**En el colegio** (`public void`, ⚙️ el profesor lo llama "calificar alumno"):
1. Buscar el alumno → `alumnoEncontrado`; buscar el profesor → `profesorEncontrado`.
2. Si **ninguno es `null`** → `profesorEncontrado.calificar(alumnoEncontrado)`.

**Dónde va `calificar`** (🕒 18:08-18:48): el profesor duda si `Profesor` tenía ya un método calificar (concluye que no). Opciones: calificar con *getter y setter* desde fuera, o ponerlo en `Profesor`. Criterio: **"calificar es una característica del profesor"**, así que va allí; pero en un ejercicio entregado, si la lógica pide otro sitio, no hay problema.

**Dentro de `calificar(alumno)`:**
- Se necesita profesor, alumno y **acceso a las asignaturas del alumno** con `getAsignaturas()`.
- Se recorren **todas** con lambda o con un `for`/`for each`. No puede salir `null` porque se está recorriendo la lista; si no hay asignaturas, no entra y queda vacío.
- A cada asignatura se le pone la calificación con `set` (tipo `double`), generada **de forma aleatoria** con `Math.random()`, con **nota mínima 1** ("como mínimo te voy a sumar un 1").
- ❓ La nota máxima no se oye. ⚙️ En el código se usa `Math.random() * 9 + 1` (rango de 1 a 10), que **es una suposición**.
- **Salario del profesor:** por cada suspenso (nota menor que 5) el profesor suma **100 euros** a su salario; si aprueba, el salario no cambia.
- ❓ El IDE marca en amarillo una variable "que nunca se utiliza". El profesor no está seguro de por qué; apunta a que no hace la igualdad sino que asigna directamente (🕒 21:15-21:44).

**`mostrarDatos` de la asignatura:** ahora muestra nombre, identificador y la nota con `%.2f` (dos decimales) precedida de "Nota:" (🕒 22:16-22:45).

```java
// ⚙️ Reconstruido, no verificado. La nota máxima y los nombres de los métodos son supuestos.
public void calificarAlumno(String dniProfesor, String dniAlumno) {
    Alumno alumnoEncontrado = estaAlumno(dniAlumno);
    Profesor profesorEncontrado = estaProfesor(dniProfesor);
    if (alumnoEncontrado != null && profesorEncontrado != null) {
        profesorEncontrado.calificar(alumnoEncontrado);
    }
}

// En Profesor
public void calificar(Alumno alumno) {
    for (Asignatura asignatura : alumno.getAsignaturas()) {
        double nota = Math.random() * 9 + 1;
        asignatura.setCalificacion(nota);
        if (nota < 5) {
            salario += 100;
        }
    }
}

// En Asignatura
public void mostrarDatos() {
    System.out.println(nombre + " (" + identificador + ") Nota: " + String.format("%.2f", calificacion));
}
```

---

### 8. El problema de las notas repetidas y la copia 🕒 22:46-31:54

**Prueba en el `main`:** dos alumnos; al primero se le matricula en las asignaturas 3 y 4; al segundo no (pero ya tiene la 1 y la 2). Se califica a ambos y se muestra su información.

**Resultado:** el primer alumno tiene FOL 6,31; IP 7,85; programación 1,19; sistemas 5,99. El segundo alumno tiene FOL 6,31 e IP 7,85 y nada más.

- Un alumno nota que **la primera y la segunda asignatura tienen la misma nota en los dos alumnos**. El profesor lo comprueba: matricula al segundo en las mismas y ve notas iguales. ❓ Hay un tramo ruidoso (🕒 26:12-27:33) y no queda claro qué probó exactamente.
- ⚠️ Lo que sí concluye la clase es que **lo que cambia en un alumno cambia en el otro** cuando comparten el mismo objeto.

**Explicación en la pizarra (🕒 27:41-31:51):**
- El colegio tiene una **lista de asignaturas** (cada una con identificador, nombre y calificación) y una **lista de alumnos** (cada alumno con nombre, DNI y su lista de asignaturas).
- **Antes:** al matricular se buscaba la asignatura *del catálogo* y se **metía esa misma** en la lista del alumno. Dos alumnos acababan con la **misma referencia**: al calificar a uno, el otro cambiaba.
- **Ahora:** se busca la asignatura (la "referencia", "el puntero de la lista"), y **no se pone esa**: se **crea un objeto nuevo con los mismos datos** y es ese el que se añade al alumno ("la intermediaria", "una copia idéntica").
- Regla: **el objeto del catálogo es "el maestro" y no se toca nunca**; cada alumno trabaja con su copia. Si se tocara el maestro, "todo el mundo toca sobre el mismo".
- Pregunta de un alumno: *¿cómo digo cuáles son los datos idénticos?* → primero se encuentra la asignatura y después se crea una nueva "con los datos que tiene la que he encontrado".

```java
// ⚙️ Reconstruido, no verificado. En la clase solo se dice "créate una nueva con los datos de la encontrada".
Asignatura copia = new Asignatura(asignaturaEncontrada.getIdentificador(),
                                  asignaturaEncontrada.getNombre());
alumnoEncontrado.getAsignaturas().add(copia);   // se añade la copia, nunca asignaturaEncontrada
```

> ❓ **Punto abierto.** La causa de las notas repetidas en las asignaturas 1 y 2 es que esas dos se dan "por defecto" al crear el alumno (🕒 05:18). La transcripción **no muestra** que se haya cambiado ese código para que también copie; solo explica el principio. Comprueba en tu código que la matrícula por defecto también crea copias.

---

### 9. Avisos del profesor y dinámica de la siguiente parte 🕒 31:54-33:00

- **Entrega: el día 17** (mes no dicho en el audio) hay que entregar **el diagrama resultante, que es el diagrama que hay que implementar** (🕒 32:19-32:44).
- ❓ Hacia el final hay un comentario sobre entregar el código el 17 por la plataforma y un comentario privado (🕒 33:03-33:42), pero está demasiado cortado para saber qué se pide exactamente. Confírmalo con el profesor.
- **Dinámica:** salen los grupos de uno en uno y **van explicando** su diagrama en la pizarra. **El resto debe intervenir y preguntar el porqué de cada cosa**; no vale que un grupo hable y los demás se desconecten.
- El profesor avisará de lo que le parezca mal o muy complicado ("cuidado con esto que es complicado"); aun así, lo que se acuerde ahí **es lo que se implementa**.
- Su método para calificar: pensar qué necesita cada método y si puede llegar hasta ello desde donde está (profesor, alumno y sus asignaturas).

---

## Apartados de estudio

### Conceptos que debes saber explicar
1. Por qué metemos en la lista del alumno una **copia** de la asignatura y no la del catálogo (referencia compartida).
2. Qué es `Optional` y por qué `findFirst`/`findAny` lo devuelven (puede no haber resultado).
3. Diferencia entre `isPresent()` y `isEmpty()`.
4. Por qué `buscarAlumno` es privado y se expone un método público.
5. Por qué el `main` no habla con `Alumno` ni `Profesor` directamente, sino con el controller.
6. Por qué se trabaja con una **copia de la lista** al filtrar.
7. Qué hace `remove(objeto)` frente a `clear()`.
8. Por qué `calificar` es una responsabilidad del profesor.

### Sintaxis que debes saber escribir
- `lista.stream().filter(x -> condicion).findFirst()` → `Optional<T>`.
- `optional.isPresent()` / `optional.isEmpty()`.
- `new ArrayList<>(otraLista)` (copia de la lista).
- `lista.remove(objeto)` y `lista.clear()`.
- `if (objeto != null) { ... } else { ... }`.
- `Math.random()` y su escalado a un rango.
- `String.format("%.2f", valor)` o `System.out.printf("%.2f", valor)`.
- Bucle `for (Tipo x : lista)` y `lista.forEach(...)`.

### Errores frecuentes mencionados en clase
- Meter en la lista del alumno **la misma referencia** que está en el catálogo: al cambiar la nota en uno, cambia en todos.
- Matricular a un alumno **dos veces** (por defecto y a mano): el profesor lo ve en la prueba.
- Intentar llamar desde fuera a un método **privado**.
- Comparar con el DNI cuando hay que comparar con el **identificador** de la asignatura.
- Pensar que `remove()` sin argumento borra "uno": solo `clear()` borra todo.
- Dar nombres confusos a las variables (de ahí `asignaturaEncontrada`).

### Puntos que la transcripción no conserva bien
- Nota máxima de la calificación aleatoria.
- El nombre exacto de varios métodos (`estaAlumno`/`buscarAlumno`) y si es "colegio" o "controller" en cada momento.
- Qué prueba concreta se hizo en 🕒 26:12-27:33 (hay ruido).
- Si la matrícula por defecto (asignaturas 1 y 2) ya hace copias.
- El mes de la entrega del día 17 y qué se entrega exactamente.
- Errores de la voz que se han corregido al redactar: "TNI" = DNI; "find any / finally" = `findAny` / `findFirst`; "sistema oprim / System of Print" = `System.out.println`; "clare" = `clear`; "not print" (🕒 10:28) no se entiende; "demi" (🕒 04:24) no se entiende.

### Preguntas tipo examen (solo con lo visto en clase)
1. Dos alumnos están matriculados en la misma asignatura del catálogo y al calificar a uno, el otro cambia de nota. ¿Por qué ocurre y cómo se evita?
2. Escribe un método privado que devuelva `true` si un alumno ya tiene una asignatura con un identificador dado, usando stream y `Optional`.
3. ¿Qué pasa si `filter` no encuentra ninguna asignatura? ¿Qué devuelve `findFirst`?
4. Escribe `expulsarAlumno(String dni)` con sus dos casos.
5. ¿Por qué se trabaja con una copia de la lista de asignaturas al filtrar?
6. Si un profesor suma 100 al salario por cada suspenso, ¿qué condición escribes en el bucle de calificar?
7. ¿Qué diferencia hay entre `profesores.remove(p)` y `profesores.clear()`?

<details><summary>Respuestas orientativas (según lo dicho en clase)</summary>

1. Porque ambas listas apuntan al mismo objeto. Se evita añadiendo al alumno una **copia nueva** con los mismos datos.
2. Ver §5.
3. `findFirst` devuelve un `Optional` vacío; `isPresent()` da `false`.
4. Ver §6.
5. Para no modificar la lista original.
6. `if (nota < 5) { salario += 100; }`
7. `remove(p)` quita ese elemento; `clear()` deja la lista vacía.

</details>

### Ficha de una página
| Hay que... | Cómo |
|---|---|
| Buscar | Método privado `estaX(dni)` → objeto o `null` |
| Exponer | Método `public` en el controller; el `main` solo llama al controller |
| ¿Está ya en la lista? | `copia.stream().filter(...).findFirst().isPresent()` |
| Matricular | Buscar alumno y asignatura → si hay ambos y no está matriculado → añadir **copia** |
| Expulsar / despedir | Buscar → si `!= null` → `lista.remove(objeto)` |
| Calificar | Colegio busca profesor y alumno → `profesor.calificar(alumno)` → recorre las asignaturas con nota aleatoria (mín. 1) → suspenso (< 5) suma 100 al salario |
| Regla de oro | **El catálogo es el maestro: nunca se toca; cada alumno tiene su copia** |
| Pendiente | Diagrama resultante de la sesión, implementarlo para el día 17 |

---
---

## Ampliación: la clase `enum` (NO es de la clase del profesor)

> Esta parte está escrita desde la teoría general de Java, **no sale de la grabación**. Los ejemplos son propios y **no están compilados** (no hay JDK en el equipo de redacción). Pruébalos en tu IDE. Si el profesor explica `enum` de otra forma, manda lo del profesor.

### E1. Qué es un `enum`

Un `enum` es un tipo especial de clase que define **un conjunto fijo y cerrado de valores con nombre** (constantes). Sirve cuando una variable solo puede valer una de unas pocas opciones conocidas de antemano: días de la semana, estados de un pedido, niveles, tipos de usuario...

Sin `enum` se suelen usar `String` o `int` ("LUNES", 1), y eso permite valores inválidos (`"LUNSE"`, `99`) que el compilador no detecta. Con `enum`, **el compilador solo admite los valores que declaraste**.

```java
// Declaración mínima (no verificado)
public enum DiaSemana {
    LUNES, MARTES, MIERCOLES, JUEVES, VIERNES, SABADO, DOMINGO
}
```
- Por convención, el tipo va en `PascalCase` y las constantes en `MAYUSCULAS_CON_GUION_BAJO`.
- Cada constante es **un objeto único** del tipo `DiaSemana`, creado automáticamente al cargar la clase.
- Se usa así: `DiaSemana hoy = DiaSemana.LUNES;`
- Un `enum` puede ir en su propio archivo (`DiaSemana.java`) o **anidado dentro de otra clase** (en ese caso es `static` implícitamente).

### E2. Cómo se usa

```java
DiaSemana hoy = DiaSemana.MARTES;

// Comparar: con ==, no hace falta equals
if (hoy == DiaSemana.MARTES) {
    System.out.println("Hoy hay clase de programación");
}

// switch clásico: dentro de case se escribe solo el nombre, sin DiaSemana.
switch (hoy) {
    case SABADO:
    case DOMINGO:
        System.out.println("Fin de semana");
        break;
    default:
        System.out.println("Día laborable");
}

// switch moderno (Java 14 o superior): con flecha, sin break
String tipo = switch (hoy) {
    case SABADO, DOMINGO -> "Fin de semana";
    default -> "Día laborable";
};
```

**Por qué `==` y no `equals`:** cada constante es un único objeto, así que `==` compara exactamente lo que queremos y no lanza `NullPointerException` si la variable de la izquierda es `null`. (`equals` también funciona, pero fallaría con `null`.)

### E3. Métodos que todo `enum` trae gratis

Todo `enum` hereda de `java.lang.Enum`, que le da estos métodos:

| Método | Qué hace | Ejemplo |
|---|---|---|
| `values()` | Devuelve un **array** con todas las constantes, en el orden declarado | `for (DiaSemana d : DiaSemana.values())` |
| `valueOf(String)` | Convierte un texto en la constante con **ese nombre exacto**; si no existe lanza `IllegalArgumentException` | `DiaSemana.valueOf("LUNES")` |
| `name()` | El nombre tal cual se escribió | `DiaSemana.LUNES.name()` → `"LUNES"` |
| `toString()` | Por defecto igual que `name()`; se puede sobrescribir | |
| `ordinal()` | Posición empezando en 0 | `DiaSemana.MARTES.ordinal()` → `1` |
| `compareTo(otro)` | Compara por el orden de declaración | |

```java
for (DiaSemana d : DiaSemana.values()) {
    System.out.println(d.ordinal() + " " + d);   // 0 LUNES, 1 MARTES...
}

try {
    DiaSemana.valueOf("lunes");                  // minúscula: no existe
} catch (IllegalArgumentException e) {
    System.out.println("Ese día no existe");
}
```

⚠️ **No uses `ordinal()` para guardar datos ni para la lógica del programa.** Si alguien cambia el orden de las constantes, el número cambia sin avisar. Úsalo solo si el orden es parte del significado.

### E4. `enum` con atributos, constructor y métodos

Un `enum` es una clase: puede tener **atributos, constructor y métodos**. Las reglas son estas:
1. Las constantes van **primero**, separadas por comas, y se cierran con **punto y coma** (`;`) si después hay más código.
2. Cada constante llama al constructor con sus argumentos entre paréntesis.
3. El constructor es **siempre privado** (aunque no lo escribas). **No se puede hacer `new`** de un `enum`.
4. Es buena práctica que los atributos sean `private final`.

```java
// Ejemplo propio (no verificado)
public enum Calificacion {
    SUSPENSO(0.0, "Suspenso"),
    APROBADO(5.0, "Aprobado"),
    NOTABLE(7.0, "Notable"),
    SOBRESALIENTE(9.0, "Sobresaliente");

    private final double notaMinima;
    private final String etiqueta;

    Calificacion(double notaMinima, String etiqueta) {   // constructor privado implícito
        this.notaMinima = notaMinima;
        this.etiqueta = etiqueta;
    }

    public double getNotaMinima() { return notaMinima; }

    @Override
    public String toString() { return etiqueta; }

    // Método estático: busca la constante que corresponde a una nota
    public static Calificacion de(double nota) {
        Calificacion resultado = SUSPENSO;
        for (Calificacion c : values()) {
            if (nota >= c.notaMinima) {
                resultado = c;
            }
        }
        return resultado;
    }
}

// Uso
Calificacion c = Calificacion.de(7.85);   // NOTABLE
System.out.println(c);                    // imprime "Notable" (toString sobrescrito)
```

> Este ejemplo reutiliza la idea del proyecto Colegio (notas de 1 a 10), pero **no se hizo en clase**.

### E5. Métodos distintos para cada constante

Se puede obligar a cada constante a implementar su propio comportamiento con un **método abstracto** en el `enum`:

```java
// Ejemplo propio (no verificado)
public enum Operacion {
    SUMA("+")  { public double aplicar(double a, double b) { return a + b; } },
    RESTA("-") { public double aplicar(double a, double b) { return a - b; } },
    PRODUCTO("*") { public double aplicar(double a, double b) { return a * b; } };

    private final String simbolo;
    Operacion(String simbolo) { this.simbolo = simbolo; }

    public abstract double aplicar(double a, double b);   // cada constante lo implementa

    public String getSimbolo() { return simbolo; }
}

// Uso
double r = Operacion.SUMA.aplicar(2, 3);   // 5.0
```

Esto sustituye a un `switch` largo: **añadir una constante nueva te obliga a escribir su comportamiento**, y el compilador avisa si te lo olvidas.

### E6. Interfaces, herencia y colecciones

- Un `enum` **puede implementar interfaces** (`public enum Rol implements Permisos`).
- Un `enum` **no puede extender otra clase** (ya extiende `java.lang.Enum`) **ni ser extendido**.
- Existen colecciones pensadas para `enum`, más rápidas y compactas que `HashMap` o `HashSet`:

```java
// No verificado
Map<DiaSemana, String> tareas = new EnumMap<>(DiaSemana.class);
tareas.put(DiaSemana.LUNES, "Entregar práctica");

Set<DiaSemana> finde = EnumSet.of(DiaSemana.SABADO, DiaSemana.DOMINGO);
Set<DiaSemana> laborables = EnumSet.complementOf(EnumSet.copyOf(finde));
```

### E7. Cuándo usar `enum` y cuándo no

| Usa `enum` si... | No lo uses si... |
|---|---|
| Los valores posibles son **pocos y fijos** | La lista puede crecer en tiempo de ejecución (ej. asignaturas del colegio: se crean y se borran) |
| Quieres que el compilador impida valores inválidos | Los valores vienen de una base de datos o los edita el usuario |
| Cada opción tiene datos o comportamiento propios | Solo necesitas una constante suelta: usa `static final` |

Ejemplo: las **asignaturas** del Colegio se crean y se eliminan, así que son objetos de una clase. El **tipo de calificación** (suspenso/aprobado/notable) es un conjunto cerrado, así que encajaría como `enum`.

### E8. Errores frecuentes con `enum`

1. **Hacer `new DiaSemana()`**: no compila. Las instancias son las constantes.
2. **Escribir `case DiaSemana.LUNES:`** en un `switch` clásico: se escribe `case LUNES:`.
3. **Olvidar el `;`** después de la última constante cuando hay atributos o métodos.
4. **`valueOf` con otro formato** (`"lunes"`, `" LUNES"`): lanza `IllegalArgumentException`. Hay que respetar mayúsculas y espacios.
5. **Hacer `switch` sobre una variable `null`**: lanza `NullPointerException`.
6. **Usar `ordinal()` como identificador** guardado en archivos o bases de datos: se rompe si cambia el orden.
7. **Atributos no `final`**: compila, pero rompe la idea de constante.
8. **Comparar con `==` objetos de distinto `enum`**: no compila.

### E9. Cómo estudiarlo bien (plan de práctica)

Leer no basta; el `enum` se aprende **escribiéndolo**. En este orden:

1. **Escribe a mano (sin copiar y pegar)** el `enum DiaSemana` de E1 y un `main` que lo recorra con `values()`.
2. **Haz un `switch`** sobre el `enum` en versión clásica y en versión con flecha. Cambia una constante de sitio y comprueba qué cambia en `ordinal()`.
3. **Provoca los errores** de E8 a propósito (un `new`, un `valueOf("lunes")`) y lee el mensaje del compilador o de la excepción.
4. **Añade atributos y constructor**: escribe `Calificacion` de E4 de memoria.
5. **Aplícalo al proyecto Colegio**: en tu copia de práctica, haz que `mostrarDatos` de `Asignatura` imprima, además de la nota, la `Calificacion` correspondiente.
6. **Explícalo en voz alta**, como en la dinámica de grupos de la clase: ¿por qué `==` y no `equals`? ¿por qué el constructor es privado?

#### Ejercicios

1. Crea `enum Estado { PENDIENTE, EN_CURSO, TERMINADO }` y un método que reciba un `Estado` e imprima un mensaje distinto para cada uno con `switch`.
2. Crea `enum Planeta` con masa y radio como atributos `final`, y un método `gravedad()`.
3. Crea `enum Talla { S, M, L, XL }` con un método estático `desdeTexto(String)` que acepte `"s"`, `" M "` o `"xl"` y devuelva la talla correcta (sin lanzar excepción: si no existe devuelve `null`).
4. Crea `enum Descuento` donde cada constante implemente `double aplicar(double precio)` con su propio cálculo (método abstracto, como E5).
5. Cuenta, usando un `EnumMap<Calificacion, Integer>`, cuántas notas de una lista caen en cada calificación.

<details><summary>Pistas de solución</summary>

1. `switch (estado) { case PENDIENTE -> ...; case EN_CURSO -> ...; case TERMINADO -> ...; }`
2. Constructor `Planeta(double masa, double radio)`; la gravedad es `G * masa / (radio * radio)` con `G = 6.67430e-11`.
3. Usa `texto.trim().toUpperCase()` y recorre `values()`; si ninguna coincide, `return null`.
4. Constantes como `SIN_DESCUENTO { public double aplicar(double p) { return p; } }` y `MITAD { ... return p / 2; }`.
5. `EnumMap<Calificacion, Integer> m = new EnumMap<>(Calificacion.class);` y `m.merge(Calificacion.de(nota), 1, Integer::sum);`

</details>

### E10. Preguntas tipo examen sobre `enum`

1. ¿Qué ventaja tiene un `enum` frente a usar `String` o `int` para representar el estado de un pedido?
2. ¿Por qué no se puede hacer `new` de un `enum`? ¿Cómo se crean entonces sus instancias?
3. ¿Qué devuelve `values()`? ¿Y `valueOf("X")` si `X` no existe?
4. ¿Por qué se compara con `==` y no con `equals`?
5. ¿Qué visibilidad tiene el constructor de un `enum`?
6. Escribe un `enum Nivel` con constantes `BAJO`, `MEDIO`, `ALTO` y un atributo `int puntos`, con su constructor y getter.
7. ¿Por qué es peligroso guardar el resultado de `ordinal()`?
8. ¿Puede un `enum` extender una clase? ¿Y implementar una interfaz?

<details><summary>Respuestas</summary>

1. El compilador impide valores inválidos y el código se lee mejor.
2. Las instancias son las propias constantes, creadas una sola vez al cargar el `enum`; su constructor es privado.
3. Un array con todas las constantes en orden; lanza `IllegalArgumentException`.
4. Porque cada constante es un objeto único, y `==` no lanza `NullPointerException` si la izquierda es `null`.
5. Privada (implícita); no se puede declarar `public`.
6. Ver E4: `BAJO(1), MEDIO(5), ALTO(10); private final int puntos; Nivel(int puntos) {...}`
7. Porque cambia si se reordenan las constantes.
8. No puede extender una clase (ya extiende `Enum`); sí puede implementar interfaces.

</details>

### E11. Ficha de una página: `enum`

| Concepto | Resumen |
|---|---|
| Qué es | Tipo con un **conjunto fijo de constantes** |
| Declarar | `enum Nombre { A, B, C }` (`;` si hay más código) |
| Usar | `Nombre x = Nombre.A;` · comparar con `==` |
| Recorrer | `for (Nombre n : Nombre.values())` |
| Texto → constante | `Nombre.valueOf("A")` (exacto, o `IllegalArgumentException`) |
| Constante → texto / posición | `name()`, `toString()`, `ordinal()` |
| Con datos | atributos `private final` + constructor (siempre privado) |
| Comportamiento propio | método `abstract` y cada constante lo implementa |
| Colecciones | `EnumMap`, `EnumSet` |
| Límites | No `new`, no extender clases, sí interfaces |
| Cuándo | Pocos valores, fijos, conocidos de antemano |
