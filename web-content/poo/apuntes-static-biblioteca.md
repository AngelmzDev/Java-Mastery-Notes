# Apuntes de clase: Java (static + ejercicio Biblioteca)

> **Procedencia:** apunte derivado aportado al proyecto; no es una transcripción original. Los ejemplos, reconstrucciones y ampliaciones conservan las advertencias de la fuente.

Extraído de dos audios de clase de programación (Java, DAM 1). Se ha quitado todo lo que no es de programación (charlas, bromas, avisos de prácticas, llamadas, etc.) y se han reescrito las explicaciones para que se entiendan sin haber oído la clase.

**Orden real de las clases** (por el contenido, no por el nombre del archivo):

| Clase | Audio | Tema |
|---|---|---|
| 1 | `audio de la primera sesión` (76 min) | `static`, factorías estáticas, enunciado del examen de la Biblioteca |
| 2 | `audio de la segunda sesión` (49 min) | Corrección del ejercicio Biblioteca: modelos, controlador, lambdas/streams |

Las notas marcadas con **⚠ Corrección** señalan sitios donde lo dicho en clase era impreciso o tenía un fallo; aquí está la versión correcta.

---

## CLASE 1: `static`

### 1.1 Instancia vs. clase

Para llamar a un método **normal** necesitas un objeto (la instancia):

```java
Biblioteca b = new Biblioteca();
b.addLibro(libro);          // necesito 'b' como intermediario
```

Para llamar a algo **static** no necesitas objeto, basta el **nombre de la clase**:

```java
int v = Elemento.getVersion();   // sin new Elemento()
```

| | Normal (de instancia) | `static` |
|---|---|---|
| Pertenece a | cada objeto | la **clase** |
| Valor | uno por objeto | **uno solo**, compartido por todos los objetos |
| Se accede con | `objeto.miembro` | `Clase.miembro` |
| Necesita `new` | sí | no |

### 1.2 Ejemplo completo: clase `Elemento`

```java
public class Elemento {
    private String nombre;
    private boolean disponible;
    private int id;
    private static int version;          // atributo estático: de la clase

    public Elemento(String nombre, boolean disponible, int id) {
        this.nombre = nombre;
        this.disponible = disponible;
        this.id = id;
        // 'version' no se inicializa aquí: no es del objeto
    }

    // getters/setters normales...

    // Getter/setter de un atributo static => TIENEN que ser static
    public static int getVersion() { return version; }
    public static void setVersion(int v) { Elemento.version = v; }   // no 'this.version'

    public void mostrarDatos() {
        System.out.println(nombre);
        System.out.println(disponible);
        System.out.println(id);
        System.out.println(Elemento.version);   // o solo 'version'; mejor con el nombre de la clase
    }
}
```

Reglas que se vieron (y por qué):

1. **Un método que devuelve o modifica un atributo `static` debe ser `static`.** Un atributo estático existe sin objetos; un método normal necesita un objeto.
2. **No se puede usar `this.version`**: `this` es "el objeto actual" y `version` no es del objeto. El IDE avisa con "no se puede referenciar en un contexto estático". Se usa `Elemento.version`.
3. **El generador del IDE (Generate → Constructor)** no incluye los atributos `static` en el constructor: no pertenecen al objeto.
4. Un `mostrarDatos()` normal **no puede** llamarse como `Elemento.mostrarDatos()`; necesita un objeto: `elemento.mostrarDatos()`.
5. Un atributo `static` sin inicializar vale el valor por defecto (`0` para `int`).

### 1.3 La demostración clave: el valor es compartido

```java
public static void main(String[] args) {
    Elemento e1 = new Elemento("Elemento 1", true, 1234);
    e1.mostrarDatos();                 // version = 0

    Elemento.setVersion(10);           // cambio la versión UNA vez, a través de la clase

    Elemento e2 = new Elemento("Elemento 2", false, 2345);
    e2.mostrarDatos();                 // version = 10  (nunca se la di a e2)
    e1.mostrarDatos();                 // version = 10  (también cambió en e1)
}
```

Aunque crees 20 000 objetos, **todos ven el mismo valor**, porque el dato vive en la clase. Si quieres una versión distinta para cada elemento, el atributo **no puede ser `static`**.

> **Peligro habitual:** creer que un `static` pertenece al objeto. Cambiarlo en un sitio lo cambia para todo el programa mientras la clase esté cargada. Úsalo solo cuando quieras de verdad un dato común.

Lo mismo con un atributo público:

```java
public static double peso;
Elemento.peso = 5.5;     // ahora TODOS los elementos tienen peso 5.5
```

### 1.4 Inicializar un atributo estático

Dos formas:

```java
// a) directamente al declararlo
private static int version = 1;

// b) bloque de inicialización estática
private static int version;
static {
    version = 1;
}
```

**⚠ Corrección.** En clase se dijo que el bloque estático "se ejecuta después del constructor" y que se parece al `init` de Kotlin. No es así en Java:

- Un bloque `static { ... }` se ejecuta **una sola vez, cuando la clase se carga** (la primera vez que se usa), **antes** de crear ningún objeto.
- Por eso, en el experimento de clase: la versión valía `1` por el bloque estático, luego se hizo `Elemento.setVersion(5)`, se creó otro objeto y siguió valiendo `5`. El bloque **no se vuelve a ejecutar**.
- Lo que se ejecuta con cada `new` es el constructor (y los bloques de instancia `{ ... }` sin `static`). El `init { }` de Kotlin se parece más a ese bloque de instancia que a un bloque estático de Java.
- Dentro de un bloque estático solo puedes usar miembros estáticos.

### 1.5 Uso real 1: identificador autoincremental

Un contador `static` es la forma de dar IDs únicos sin pedirlos (como una clave primaria `AUTO_INCREMENT` en base de datos):

```java
public class Elemento {
    private static int contador = 1;     // el siguiente ID a repartir
    private int id;
    private String nombre;
    private boolean disponible;

    public Elemento(String nombre, boolean disponible) {
        this.id = contador;              // le asigno el valor actual
        contador++;                      // y lo incremento para el siguiente
        this.nombre = nombre;
        this.disponible = disponible;
    }
}
// Crear 20 elementos => IDs 1, 2, ..., 20, imposible repetir
```

(En clase se usó `version` con `getVersion()/setVersion()` para esto; aquí se llama `contador`, que es más claro.)

Preguntas que surgieron:

- **¿Y si quiero que solo algunos objetos sean autoincrementales?** Dos constructores: uno que recibe el `id` y se lo asigna directamente, y otro sin `id` que usa el contador. Ojo: con el `id` manual puedes repetir un ID; con el contador no.
- **¿Un `static boolean` aleatorio tendría sentido?** No: no hay razón para que la *clase* sea "sí o no". Los estáticos tienen sentido para datos realmente comunes (contadores, constantes, configuración).

### 1.6 Uso real 2: métodos de factoría estáticos

Un método `static` que **devuelve un objeto ya creado**:

```java
public static Elemento crearElemento(String nombre) {
    return new Elemento(nombre, false);
}

// Uso, sin new:
Elemento e3 = Elemento.crearElemento("Elemento 3");
e3.mostrarDatos();
```

Para qué sirve: cuando crear el objeto requiere lógica (conectarse a un servidor, traer datos, procesarlos y después construir). Esa lógica va dentro de la factoría. No es un constructor (no tiene su forma) pero hace de constructor. En un ejemplo tan simple aporta poco; hay que conocerlos.

### 1.7 Aviso para más adelante: `serialVersionUID`

Cuando se escriban **objetos en ficheros** (flujos de objetos), las clases llevan un atributo estático que actúa como "código de barras" de la clase:

```java
private static final long serialVersionUID = 1L;
```

Al leer el fichero, Java compara ese código con el de la clase para saber si puede reconstruir el objeto. No sirve para buscar elementos. Se verá en el tema de ficheros.

---

### 1.8 Enunciado del examen del año pasado: gestión de una biblioteca

El profesor reparte el examen real del año pasado y se hace en clase (el de este año será de dificultad parecida). **Hay que entregar el diagrama de clases y el desarrollo.**

**Clase `Biblioteca`** (gestiona préstamos y consulta de libros disponibles)
- Atributos: `nombre`, `prestamos` (activos y finalizados), `recaudacion` (dinero cobrado en multas).
- Métodos:
  - Constructores necesarios.
  - `registrarPrestamo`: añade un préstamo a la lista **solo si el socio no tiene ya uno activo** (un socio no puede tener dos préstamos a la vez).
  - `finalizarPrestamo`: recibe el DNI del socio, busca su préstamo activo, lo marca como finalizado, calcula la multa si hay retraso, la suma a la recaudación y muestra un recibo (datos del socio, libro, fecha de devolución y multa aplicada).
  - `listarPrestamos`: todos los registrados.
  - `listarPrestamosActivos`: solo los activos.

**Clase `Préstamo`**
- Atributos: `socio`, `libro`, `diasPrestamo` (días que se deja el libro), `diasRetraso` (días de retraso al devolver; 0 si es a tiempo), `activo` (false si ya se devolvió).
- Métodos: constructores, `calcularMulta(double precioPorDia)`, `mostrarDatos`.
- `calcularMulta` devuelve el importe: multa aleatoria entre **5 y 10** si hay entre 1 y 10 días de retraso, entre **11 y 20** si hay más de 10.

**Clase `Libro`**: `titulo`, `autor`, `codigo` (identificador único); constructores y `mostrarDatos`.

**Clase `Socio`**: `nombre`, `dni`, `telefono`; constructores y `mostrarDatos`.

**Clase principal** (el menú no era obligatorio): crear una biblioteca, 2 socios, 4 libros, un préstamo por socio, añadirlos, finalizar el de dos socios simulando distintos días de retraso (con y sin multa), mostrar los préstamos activos y la recaudación total.

**Reglas del diagrama de clases:** solo se pintan las clases y atributos base del enunciado. Si necesitas más clases, atributos o métodos para que funcione, añádelos (siempre que tengan sentido).

**Consejo sobre el estilo de examen:** de momento el enunciado es una "guía" (haz este atributo, este método). Más adelante será texto libre: "haz una aplicación que gestione los préstamos…", y tú decides clases, atributos y métodos.

#### Fragmentos de la resolución en vivo (alumnos)

El resto del audio son alumnos resolviendo el examen con el profesor al lado; la grabación de esa parte es muy pobre. Lo aprovechable:

- Los **días** de préstamo y retraso son `int` (son días, no fechas).
- `activo` es `boolean`.
- Para getters/setters/constructores se puede usar **Lombok** (`@Getter`, `@Setter`, `@AllArgsConstructor`, `@NoArgsConstructor`) en vez de generarlos a mano.
- Para el `codigo` del libro se usó el truco de la sección 1.5: un contador `static` que se incrementa en el constructor para que no se repita.
- `Préstamo` guarda un objeto `Socio` y un objeto `Libro` (no sus datos sueltos).
- No olvides el constructor vacío si luego lo vas a necesitar (a un alumno se le olvidó y tuvo que añadirlo después).
- Un error típico que apareció: "importe una constante estática" al usar una variable (`menu`) que no estaba definida en ese ámbito.

---

## CLASE 2: Corrección del ejercicio Biblioteca (modelos + controlador)

Arquitectura: **modelos** (`Libro`, `Socio`, `Prestamo`) = solo datos y poca lógica; **controlador** (`Biblioteca`) = donde está "la chicha": junta todo y busca, registra y finaliza. *"Los modelos no deberían tardar más de 10 minutos; el trabajo gordo está en el controlador."*

### 2.1 Modelos

#### `Libro`
```java
public class Libro {
    private int id;
    private String titulo;
    private String autor;

    public Libro() { }                                   // constructor vacío (se necesitará en el siguiente tema)
    public Libro(int id, String titulo, String autor) {...}
    // getters y setters

    public void mostrarDatos() {
        System.out.println("Libro: " + id + " | " + titulo + " | " + autor);
    }
}
```

#### `Socio`
```java
public class Socio {
    private String dni;
    private String nombre;
    private int telefono;

    public Socio() { }
    public Socio(String dni, String nombre, int telefono) {...}
    // getters y setters
    public void mostrarDatos() {...}
}
```

**Sobre `toString` vs `mostrarDatos`.** En clase se generó `toString` con el asistente del IDE y se le quitó el `@Override` renombrándolo `mostrarDatos`. Motivo del profesor: por ahora no conviene sobrescribir `toString` porque con **herencia** puede ocultar cosas y ser peligroso.

El peligro concreto que explicó: la **referencia cíclica**. Si `Prestamo.toString()` imprime el objeto `Socio` y ese `Socio` imprimiera sus préstamos, cada uno llama al `toString` del otro sin fin y el programa se rompe (`StackOverflowError`). Por eso, dentro de `mostrarDatos` de `Prestamo` se imprimen **campos concretos** (el DNI del socio, el título del libro), no el objeto entero.

#### `Prestamo`
```java
public class Prestamo {
    private Socio socio;           // garantiza que un préstamo siempre tiene socio
    private Libro libro;           // y libro
    private int diasPrestamo;      // días que se le presta
    private int diasRetorno;       // días que tarda en devolverlo
    private boolean activo;

    public Prestamo(Socio socio, Libro libro, int diasPrestamo, int diasRetorno) {
        this.socio = socio;
        this.libro = libro;
        this.diasPrestamo = diasPrestamo;
        this.diasRetorno = diasRetorno;
        this.activo = true;        // ver corrección abajo
    }
    // getters y setters

    public void mostrarDatos() {
        System.out.println("Socio: " + socio.getDni()
            + " | Libro: " + libro.getTitulo()
            + " | Días préstamo: " + diasPrestamo
            + " | Días retorno: " + diasRetorno
            + " | Activo: " + activo);
    }
}
```

Nota de diseño del profesor: `Prestamo` es un **modelo**, no tiene listas de libros ni de socios; solo *un* socio y *un* libro. No puede buscar nada. Las búsquedas viven en `Biblioteca`, que es donde están todos los elementos.

**⚠ Corrección.** En clase se dijo que `activo` no hacía falta en el constructor "porque un `boolean` se inicializa a false". Dos cosas:
- Un `boolean` de atributo vale `false` por defecto (no "cero"), correcto, pero
- un préstamo **nuevo debe estar activo**. Si queda en `false`, `registrarPrestamo` creará préstamos que nacen "finalizados" y nunca saldrán como activos. Por eso aquí se inicializa a `true` en el constructor.

#### `calcularMulta` (el único método con lógica en los modelos)

Regla del enunciado:
- Retraso = días que lo devuelves − días que te lo prestaron.
- Entre 1 y 10 días de retraso → factor aleatorio entre **5 y 10**.
- Más de 10 días → factor aleatorio entre **11 y 20**.
- Sin retraso (o devuelto antes de tiempo) → multa **0**.

```java
public double calcularMulta(double precioPorDia) {
    int retraso = diasRetorno - diasPrestamo;       // se calcula UNA vez

    if (retraso >= 1 && retraso <= 10) {
        int factor = (int) (Math.random() * 6) + 5;      // 5..10
        return precioPorDia * retraso * factor;
    } else if (retraso > 10) {
        int factor = (int) (Math.random() * 10) + 11;    // 11..20
        return precioPorDia * retraso * factor;
    }
    return 0;                                       // sin retraso: no hay multa
}
```

Puntos que se explicaron:

- **Por qué no vale un `else` final.** Con `else`, el caso "te lo prestaron 10 días y lo devolviste en 5" (retraso = −5) entraría en una de las ramas y cobraría multa, cuando lo has devuelto **antes**. Hay que acotar los casos con condiciones explícitas y devolver `0` en el resto.
- **Fórmula de un aleatorio entre `a` y `b` (ambos incluidos):**
  `(int) (Math.random() * (b - a + 1)) + a`
  - `Math.random()` da un `double` en `[0, 1)`.
  - Multiplicar por `(b - a + 1)` da `[0, b-a+1)`; el cast `(int)` trunca a `0..(b-a)`.
  - Sumar `a` lo desplaza a `a..b`.
  - Por eso 5..10 es `*6 + 5` y 11..20 es `*10 + 11`.
- **Evitar repetir la operación** `diasRetorno - diasPrestamo`: guardarla en una variable (`retraso`). Si la lógica cambia, se cambia en un solo sitio, no en veinte.
- El método **devuelve cuánto hay que pagar**; quien lo llama decide qué hacer con ese número (mostrarlo, sumarlo a la recaudación). Como es un número aleatorio, si lo necesitas más de una vez **guárdalo en una variable**; si vuelves a llamar al método saldrá otro distinto.
- Si `Math.random() * ...` te da `double`, hay que castear a `int` (o devolver `double`, como arriba).

> *Nota sobre el audio:* entre los minutos 10 y 14 de esta clase la transcripción se repite en bucle por mala calidad de la grabación; el contenido de esta sección se ha reconstruido a partir de la explicación coherente anterior y posterior.

### 2.2 Controlador: `Biblioteca`

```java
public class Biblioteca {
    private ArrayList<Libro> libros;
    private ArrayList<Socio> socios;
    private ArrayList<Prestamo> prestamos;
    private double recaudacion;          // empieza en 0: todavía no se ha cobrado multa

    public Biblioteca() {
        // ¡Hay que inicializar las listas! Si no, NullPointerException
        this.libros = new ArrayList<>();
        this.socios = new ArrayList<>();
        this.prestamos = new ArrayList<>();
        // Para probar sin pedir datos por consola, se registran 2 libros y 2 socios por defecto:
        libros.add(new Libro(1, "Libro 1", "Autor 1"));
        libros.add(new Libro(2, "Libro 2", "Autor 2"));
        socios.add(new Socio("1234A", "Socio 1", 123));
        socios.add(new Socio("5678B", "Socio 2", 456));
    }
    // getters y setters (todos los atributos son privados)
}
```

#### Métodos auxiliares privados de búsqueda

Se hacen privados porque solo sirven dentro de esta clase. Devuelven el elemento o `null` si no existe. Con ellos el resto de métodos queda muchísimo más sencillo.

```java
private Socio estaSocio(String dni) {
    return socios.stream()
            .filter(s -> s.getDni().equalsIgnoreCase(dni))   // lambda: condición de búsqueda
            .findFirst()                                     // me quedo con el primero
            .orElse(null);                                   // si no hay ninguno, null
}

private Libro estaLibro(int id) {
    return libros.stream()
            .filter(l -> l.getId() == id)
            .findFirst()
            .orElse(null);
}
```

Cómo leerlo: *"de los socios, recórrelos; deja solo los que tengan este DNI; dame el primero; si no hay ninguno, `null`."* Hacerlo con un `for` + `if` también valdría, pero con la lambda es más corto. (`findAny` y `findFirst` dan igual aquí.)

#### Registrar socio y libro (misma idea: no duplicar el identificador)

```java
public void registrarSocio(Socio socio) {
    if (estaSocio(socio.getDni()) != null) {
        System.out.println("DNI ya utilizado");
    } else {
        socios.add(socio);
        System.out.println("Socio dado de alta correctamente");
    }
}

public void registrarLibro(Libro libro) {
    if (estaLibro(libro.getId()) != null) {
        System.out.println("ID ya en uso");
    } else {
        libros.add(libro);
        System.out.println("Libro dado de alta correctamente");
    }
}
```

#### Mostrar préstamos

```java
public void mostrarPrestamos() {
    prestamos.forEach(Prestamo::mostrarDatos);       // recorre todos
}

public void mostrarPrestamosActivos() {
    prestamos.stream()
            .filter(Prestamo::isActivo)              // solo los activos
            .forEach(Prestamo::mostrarDatos);        // y los muestra
}
```

`Prestamo::isActivo` y `Prestamo::mostrarDatos` son **referencias a método**: sirven cuando el método no recibe parámetros. Es exactamente lo mismo que la forma larga con lambdas:

```java
for (Prestamo p : prestamos) {
    if (p.isActivo()) {
        p.mostrarDatos();
    }
}
```

*"Lo normal y corriente es encontrarte la versión larga; la de una línea es solo más corta."*

#### Preguntas auxiliares: ¿ya está prestado el socio / el libro?

```java
private boolean prestamoActivoSocio(String dni) {
    return prestamos.stream()
            .anyMatch(p -> p.isActivo() && p.getSocio().getDni().equalsIgnoreCase(dni));
}

private boolean prestamoActivoLibro(int idLibro) {
    return prestamos.stream()
            .anyMatch(p -> p.isActivo() && p.getLibro().getId() == idLibro);
}
```

- Aquí **no** usamos `filter` porque no queremos la lista de préstamos que cumplen, solo saber **sí o no**. Eso es `anyMatch`: devuelve `boolean` (`true` si algún elemento cumple la condición).
- Se sacan a métodos auxiliares para que, si cambia la regla, se cambie en un solo sitio.

#### `registrarPrestamo`

```java
public void registrarPrestamo(String dni, int idLibro) {
    Socio socioEncontrado = estaSocio(dni);
    Libro libroEncontrado = estaLibro(idLibro);

    if (socioEncontrado != null && libroEncontrado != null) {
        if (!prestamoActivoSocio(dni) && !prestamoActivoLibro(idLibro)) {
            prestamos.add(new Prestamo(socioEncontrado, libroEncontrado, 10, 15));
            System.out.println("Préstamo registrado");
        } else {
            System.out.println("No se puede dar el préstamo: socio o libro ya tienen uno activo");
        }
    } else {
        System.out.println("Socio o libro no encontrado");
    }
}
```

Condiciones, en orden:
1. El socio existe en la biblioteca.
2. El libro existe en la biblioteca.
3. El socio **no** tiene ya un préstamo activo.
4. El libro **no** está ya prestado.

(Los días `10` y `15` están fijos para probar; lo correcto sería pedirlos por consola o como parámetros.)

#### `finalizarPrestamo`: aquí **no** se usa stream

```java
public void finalizarPrestamo(String dni, double precioPorDia) {
    for (Prestamo p : prestamos) {
        if (p.isActivo() && p.getSocio().getDni().equalsIgnoreCase(dni)) {
            p.setActivo(false);                          // se queda en la lista como histórico
            double multa = p.calcularMulta(precioPorDia);
            recaudacion += multa;
            System.out.println("Préstamo finalizado. Multa aplicada: " + multa);
            break;                                       // solo hay un préstamo activo por socio
        }
    }
}
```

Decisiones:
- El préstamo **no se borra** de la lista: se marca `activo = false` para conservar el registro de todos los préstamos.
- La multa se guarda en una variable porque es aleatoria: si la calculas dos veces, sale dos números distintos.
- Se suma a la `recaudacion` y se muestra el recibo.
- Se sale con `break` porque un socio solo puede tener un préstamo activo.

**⚠ Corrección sobre los streams.** En clase se explicó que "el stream trabaja con una copia, así que no vale para modificar el original". Matiz importante:
- Un stream **no copia la lista ni los objetos**. Si haces `prestamos.stream().filter(...).forEach(p -> p.setActivo(false))`, sí modificas los objetos originales (son los mismos).
- Lo que **no** puedes hacer es añadir o quitar elementos de la lista mientras la recorres con el stream.
- Aquí el `for` es preferible porque hacemos varias cosas en cada iteración (desactivar, calcular multa, sumar, imprimir) y salimos con `break`; con un stream sería más incómodo. Es una decisión de legibilidad, no una limitación del stream.

### 2.3 Método de trabajo para el examen

El consejo más repetido del profesor:

1. **Antes de escribir código, escribe en comentarios, en español, qué tiene que hacer el método.** Por ejemplo, en `finalizarPrestamo`:
   `// recorrer los préstamos`
   `// si el préstamo está activo y el DNI del socio coincide: ...`
   `// ponerlo inactivo, calcular multa, sumarla a la recaudación`
2. Después traduce cada comentario a código. *"Esto no es código, esto son palabras. ¿Sé recorrer? Con un `for each`. ¿Sé preguntar esto? Con un `if` dentro. ¿O me sé la lambda?"* Tirarse directo al código es donde uno se bloquea.
3. **Si ves que repites la misma comprobación varias veces** (¿existe el socio?, ¿existe el libro?), sácala a un **método auxiliar**. No es obligatorio, pero ahorra mucho tiempo y errores.
4. **Primero que funcione, luego que sea limpio.** Si lo haces mal pero funciona, sigue siendo válido; con la práctica irás viendo cuándo conviene extraer métodos auxiliares, qué tipo devolver (un `boolean` vs. el objeto en sí, según lo que vayas a hacer luego con él), etc.
5. Los métodos auxiliares como `estaLibro`/`estaSocio` **no vendrán pedidos en el examen**: te tienes que dar cuenta tú de que los necesitas.

Sobre el examen: será de una complejidad parecida a este ejercicio (el profesor estimó que ~70 % es fácil de resolver y el 100 % exige más). Quedó pendiente, como mejora del ejercicio, **validar que no se repita el DNI al registrar socios** (ya resuelto arriba en `registrarSocio`) y pedir los días de préstamo por consola en vez de dejarlos fijos.

---

## Resumen de conceptos

| Concepto | Una frase |
|---|---|
| `static` (atributo) | Pertenece a la clase; hay una sola copia compartida por todos los objetos |
| `static` (método) | Se llama con `Clase.metodo()`, sin `new`; solo puede usar miembros estáticos |
| `this` en un static | No existe: el método no está asociado a ningún objeto |
| Contador autoincremental | Atributo `static` que se incrementa en el constructor para dar IDs únicos |
| Bloque `static { }` | Se ejecuta una vez, al cargar la clase |
| Factoría estática | Método `static` que devuelve un objeto ya construido (para lógica compleja) |
| Modelo vs. controlador | Modelo = datos; controlador = lógica que une y busca en varias colecciones |
| Método auxiliar privado | Para extraer lógica repetida (`estaSocio`, `estaLibro`) |
| `filter` + `findFirst` + `orElse(null)` | Buscar un elemento en una lista o `null` si no existe |
| `anyMatch` | "¿Alguno cumple la condición?" → `boolean` |
| `forEach(Clase::metodo)` | Referencia a método para recorrer sin parámetros |
| Referencia cíclica | A imprime B y B imprime A → desbordamiento; imprime campos, no objetos |
| `(int)(Math.random() * (b-a+1)) + a` | Entero aleatorio entre `a` y `b` incluidos |
