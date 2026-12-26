# Programación DAM — Día 11

> **Procedencia:** apunte derivado aportado al proyecto; no es una transcripción original. Los ejemplos, reconstrucciones y ampliaciones conservan las advertencias de la fuente.

**Cierre de colecciones: gestor bancario con `HashMap` e introducción a la programación orientada a objetos (POO)**  
**24 de noviembre de 2026**

> **Fuentes:** `primera transcripción` (3.741 líneas) y `segunda transcripción` (808 líneas). Estos apuntes reconstruyen el contenido docente de ambas transcripciones. El código original del gestor bancario (`Main.java`), facilitado posteriormente por el alumno, complementa ambas transcripciones y se reproduce íntegramente en el apartado 12.1. Los demás ejemplos son reconstrucciones didácticas; la versión corregida del banco se conserva por separado. Las precisiones técnicas que corrigen afirmaciones ambiguas o erróneas se identifican expresamente. Se ha excluido la charla de donación de sangre y las conversaciones ajenas a la asignatura.

## Índice

- [Bloque I. Gestor bancario con HashMap](#bloque-i-gestor-bancario-con-hashmap)
- [Bloque II. Introducción a la programación orientada a objetos](#bloque-ii-introducción-a-la-programación-orientada-a-objetos)
- [Bloque III. Primera clase propia: Coche](#bloque-iii-primera-clase-propia-coche)
- [Bloque IV. Constructores y sobrecarga](#bloque-iv-constructores-y-sobrecarga)
- [Bloque V. Acceso a los atributos](#bloque-v-acceso-a-los-atributos)
- [Repaso final](#repaso-final)

---

## Bloque I. Gestor bancario con HashMap

*Primera transcripción, líneas 1–823, contrastada con el código original del gestor bancario facilitado posteriormente.*

### 1. Analizar el problema antes de escribir código

El ejercicio consiste en gestionar cuentas corrientes desde un menú. Cada cuenta tiene cinco datos: identificador autoincremental, número de cuenta, titular, PIN y saldo. La aplicación debe poder abrir cuentas, consultarlas, ingresar dinero, retirarlo y gestionar las cuentas bloqueadas.

| Opción | Operación |
|---:|---|
| 1 | Abrir una cuenta |
| 2 | Consultar una cuenta |
| 3 | Ingresar saldo |
| 4 | Retirar saldo |
| 5 | Mostrar cuentas bloqueadas |
| 6 | Eliminar cuentas bloqueadas |
| 7 | Salir |

Antes de programar cada opción, hay que decidir qué datos se almacenan, cómo se identifica cada cuenta y qué operaciones se repetirán. El criterio principal para escoger la colección es que las cuentas se buscan por su **número de cuenta**, no por la posición en que se añadieron.

### 2. Estructura de almacenamiento: `HashMap<Integer, Object[]>`

```java
private static HashMap<Integer, Object[]> listaCuentas = new HashMap<>();
private static int id = 1;
```

- `Integer`: tipo de la clave, correspondiente al número de cuenta.
- `Object[]`: tipo del valor, un array que agrupa los datos de la cuenta.
- `private`: restringe el acceso directo a los miembros de la clase.
- `static`: permite utilizar la misma colección y el mismo contador desde los métodos estáticos del ejercicio.

La colección se inicializa una sola vez, fuera del `main`, para que todas las operaciones trabajen sobre ella. El contador también se declara a nivel de clase.

#### 2.1. Distribución de datos dentro de cada cuenta

| Índice del `Object[]` | Dato | Tipo concreto utilizado |
|---:|---|---|
| 0 | Identificador | `Integer` |
| 1 | Número de cuenta | `Integer` |
| 2 | Titular | `String` |
| 3 | PIN | `Integer` |
| 4 | Saldo | `Integer` |

```java
Object[] cuenta = {1, 3456, "Ana", 1234, 500};
listaCuentas.put(3456, cuenta);
```

Representación:

```text
HashMap
  clave 3456 ──> [1, 3456, "Ana", 1234, 500]
                    0    1      2      3    4
  clave 7890 ──> [2, 7890, "Titular B", 4321, 250]
```

La clave del mapa y el número de cuenta guardado en el array deben coincidir en este diseño. Se conserva el número dentro del registro para disponer de él al recibir únicamente el `Object[]`.

**Distinción fundamental:** `listaCuentas.get(3456)` busca por clave. `cuenta[4]` consulta el saldo por índice. Son dos niveles de acceso distintos.

```java
Object[] cuentaEncontrada = listaCuentas.get(3456);
int saldo = (Integer) cuentaEncontrada[4];
```

El `HashMap` contiene arrays, no una lista de cinco valores independientes. Se crea un nuevo `Object[]` por cada cuenta nueva, no un mapa nuevo por cada operación.

### 3. Identificador autoincremental

El identificador no se pide al usuario. Se asigna automáticamente y se incrementa para la siguiente cuenta.

```java
private static int id = 1;

// Dentro del método de apertura:
Object[] cuenta = {id, numeroCuenta, titular, pin, saldo};
id++;
```

Si la primera cuenta tiene identificador `1`, la siguiente tendrá `2` y después `3`.

**Error comentado:** utilizar `listaCuentas.size()` como identificador. Si se elimina una cuenta, el tamaño disminuye y podría reutilizarse un identificador que ya está asignado a otra cuenta. El contador independiente no retrocede al eliminar registros.

| Acción | Identificadores existentes | Próximo identificador |
|---|---|---:|
| Abrir A y B | 1, 2 | 3 |
| Eliminar A | 2 | 3 |
| Abrir C | 2, 3 | 4 |

### 4. Organización del menú y de los métodos

Se utiliza un `Scanner`, un `do-while` para mantener el menú activo y un `switch` para seleccionar la operación.

```java
int opcion;
Scanner scanner = new Scanner(System.in);

do {
    // Mostrar las siete opciones.
    opcion = scanner.nextInt();

    switch (opcion) {
        case 1 -> {
            // Abrir cuenta.
        }
        case 2 -> {
            // Consultar cuenta.
        }
        // Resto de opciones...
        case 7 -> System.out.println("Saliendo...");
    }
} while (opcion != 7);
```

El código original utiliza `case ... ->`, sin necesidad de `break` al terminar cada rama. La interacción con el usuario se mantiene en el menú: pedir datos, leerlos y llamar al método adecuado. Las operaciones de búsqueda y gestión se separan en métodos. Durante la demostración, parte de la validación se escribe en los `case` y se señala que puede extraerse para no repetir código.

### 5. Opción 1: abrir una cuenta

#### 5.1. Datos requeridos

El usuario introduce titular, PIN y saldo. El número de cuenta se genera aleatoriamente, en torno al intervalo de 1.000 a 10.000. El identificador procede del contador de clase.

El código original confirma la fórmula exacta:

```java
int nCuenta = (int) (Math.random() * 9001) + 1000;
```

`Math.random()` devuelve un valor desde `0.0` incluido hasta `1.0` excluido. Al multiplicar por `9001` y convertir a `int`, se obtiene un entero entre `0` y `9000`. Al sumar `1000`, el número de cuenta queda entre `1000` y `10000`, ambos incluidos.

#### 5.2. Buscar antes de insertar

El número de cuenta debe ser único. Antes de guardar el registro hay que comprobar si ya existe una cuenta con esa clave.

```java
public static Object[] buscarCuenta(int numeroCuenta) {
    return listaCuentas.get(numeroCuenta);
}
```

Este método devuelve:

- El `Object[]` asociado a la clave, si existe.
- `null`, si no existe en el mapa del ejercicio.

Aquí se aprecia la ventaja de utilizar un mapa para buscar por clave. Con una lista de registros habría que recorrerla y comprobar el número de cada cuenta. Con el mapa se consulta directamente la asociación mediante `get()`.

#### 5.3. Implementar la apertura

Código original del método:

```java
public static boolean abrirCuenta(String titular, int saldo, int pin, int nCuenta) {
    if (buscarCuenta(nCuenta) == null) {
        Object[] cuenta = new Object[]{id, nCuenta, titular, pin, saldo};
        id++;
        listaCuentas.put((Integer) cuenta[1], cuenta);
        System.out.println("Tu numero de cuenta es " + nCuenta);
        return true;
    }
    return false;
}
```

**Razonamiento paso a paso:**

1. Buscar por número de cuenta.
2. Si la búsqueda devuelve `null`, no existe una cuenta con esa clave.
3. Crear un array con los cinco datos.
4. Incrementar `id` para la siguiente cuenta.
5. Insertar el par clave-valor en el mapa.
6. Mostrar el número de cuenta y devolver `true`. Si la clave ya existía, devolver `false` sin insertar ni incrementar el identificador.

El código original confirma que no hay un bucle de regeneración automática cuando se produce una colisión: la apertura devuelve `false`.

#### 5.4. Por qué hay que convertir `cuenta[1]` a `Integer`

```java
listaCuentas.put((Integer) cuenta[1], cuenta);
```

El tipo declarado de `cuenta[1]` es `Object`, aunque sabemos que dentro se ha guardado un `Integer`. La clave del mapa exige `Integer`. El *casting* expresa ese tipo concreto.

Si el método ya dispone del parámetro `numeroCuenta`, puede utilizarlo sin convertir el elemento del array:

```java
listaCuentas.put(numeroCuenta, cuenta);
```

Ambas formas representan la misma asociación si los datos son coherentes. El primer enfoque resulta útil cuando el único dato disponible es el registro completo.

> **Precisión técnica — retorno de `put`:** durante la explicación se sugiere interpretar el retorno como el registro recién insertado o como prueba de éxito. En Java, `put` devuelve el **valor anterior** asociado a la clave, o `null` si no había valor anterior. Por tanto, insertar una cuenta nueva correctamente suele devolver `null`. No se debe confundir con el `boolean` de `abrirCuenta`. Si una clave ya existe, `put` sustituye su valor; por eso se comprueba la duplicidad previamente.

#### 5.5. Mostrar el resultado: operador ternario

Primero se plantea un `if/else` según el resultado booleano:

```java
if (abrirCuenta(titular, saldo, pin, numeroCuenta)) {
    System.out.println("Cuenta abierta correctamente");
} else {
    System.out.println("Fallo en el proceso");
}
```

Se simplifica utilizando una expresión ternaria dentro de `println`:

```java
System.out.println(abrirCuenta(titular, saldo, pin, numeroCuenta)
        ? "Cuenta abierta correctamente"
        : "Fallo en el proceso");
```

Forma general: `condicion ? valorSiTrue : valorSiFalse`. No es obligatorio asignar el resultado a una variable; puede utilizarse como argumento de un método.

### 6. Opción 2: consultar una cuenta

La consulta exige número de cuenta, titular y PIN. No basta con encontrar una cuenta por su clave: deben coincidir los tres datos.

```java
Object[] cuentaBuscar = buscarCuenta(numeroCuenta);

if (cuentaBuscar != null
        && cuentaBuscar[2].toString().equalsIgnoreCase(titular)
        && (Integer) cuentaBuscar[3] == pin) {
    mostrarDatos(cuentaBuscar);
} else {
    System.out.println("No existe esa cuenta o los datos no coinciden");
}
```

Orden lógico de las comprobaciones:

1. ¿Existe la cuenta con ese número?
2. ¿Coincide el titular guardado con el que se ha introducido?
3. ¿Coincide el PIN guardado con el que se ha introducido?
4. Si se cumplen las tres condiciones, mostrar los datos.

El operador `&&` permite exigir que todas las condiciones sean verdaderas. **Precisión técnica:** Java evalúa `&&` de izquierda a derecha y se detiene cuando encuentra una condición falsa. Comprobar primero `cuentaBuscar != null` evita acceder a posiciones de un array inexistente. El código original usa `toString().equalsIgnoreCase(titular)` para comparar el titular sin distinguir mayúsculas y minúsculas. En el `case 2` aparece además un `println("Indica saldo")` sin lectura posterior: es un mensaje sobrante, no un dato necesario para consultar.

#### 6.1. Mostrar los datos con `for-each`

```java
public static void mostrarDatos(Object[] cuenta) {
    System.out.println("Los datos de la cuenta son:");
    for (Object item : cuenta) {
        System.out.println(item);
    }
}
```

Cada vuelta entrega un `Object`, porque los datos de la cuenta tienen diferentes tipos. No hace falta convertirlos para imprimirlos. El recorrido sencillo muestra los datos uno detrás de otro, pero no distingue automáticamente si el elemento actual corresponde al titular, al PIN o al saldo. Si se requieren etiquetas, hay que identificar cada posición de alguna forma.

El método se reutiliza en la consulta y en el listado de bloqueados, en lugar de repetir el mismo código.

> El ejercicio muestra el registro completo, incluido el PIN. Se trata de una práctica de colecciones, no del diseño de una aplicación bancaria real.

### 7. Opción 3: ingresar saldo

Primero se solicita número de cuenta, titular, PIN y cantidad a ingresar. Se busca la cuenta y se comprueban los datos igual que en la consulta.

```java
Object[] cuentaBuscar = buscarCuenta(numeroCuenta);
if (cuentaBuscar != null
        && cuentaBuscar[2].toString().equalsIgnoreCase(titular)
        && (Integer) cuentaBuscar[3] == pin) {
    if (cantidad > 0) {
        cuentaBuscar[4] = (Integer) cuentaBuscar[4] + cantidad;
    } else {
        System.out.println("No se puede ingresar saldo negativo o cero");
    }
} else {
    System.out.println("Datos de cuenta incorrectos");
}
```

**Qué hay que comprender:** la posición `4` almacena un `Object`; el operador de suma necesita un número. Por eso se convierte a `Integer` antes de operar.

```java
cuentaBuscar[4] = (Integer) cuentaBuscar[4] + cantidad;
```

No se puede aplicar directamente una suma numérica a un `Object` como si su tipo declarado fuera `int`. También se puede leer el saldo convertido en una variable, realizar la operación y reasignar la posición.

**Ejemplo:** saldo anterior `500`, ingreso `200`, nuevo saldo `700`. Si la cantidad es cero o negativa, no se modifica el saldo.

### 8. Opción 4: retirar saldo

La búsqueda y comprobación de datos son las mismas. Lo que cambia es la operación y la condición adicional: no se permite que el saldo resultante sea inferior a `-1000`.

```java
Object[] cuentaBuscar = buscarCuenta(numeroCuenta);
if (cuentaBuscar != null
        && cuentaBuscar[2].toString().equalsIgnoreCase(titular)
        && (Integer) cuentaBuscar[3] == pin) {
    int saldoResultante = (Integer) cuentaBuscar[4] - cantidad;

    if (cantidad > 0 && saldoResultante >= -1000) {
        cuentaBuscar[4] = saldoResultante;
    } else {
        System.out.println("No se puede retirar esa cantidad");
    }
}
```

El código original confirma que se escribió `saldo > 0 && ((Integer) cuentaBuscar[4] - saldo < -1000)`. **Esa condición está invertida respecto a la regla verbalizada**: permite precisamente los saldos inferiores a -1000 y rechaza los demás. El fragmento anterior y la tabla siguiente son la corrección técnica según la regla que se repite al final del razonamiento: una retirada positiva puede dejar el saldo en `-1000`, pero no en `-1001` ni por debajo. Las cuentas con saldo `<= -1000` se consideran bloqueadas en el listado.

| Saldo anterior | Retirada | Saldo resultante | ¿Se permite? |
|---:|---:|---:|---|
| 500 | 200 | 300 | Sí |
| 100 | 300 | -200 | Sí |
| 0 | 1000 | -1000 | Sí |
| 0 | 1001 | -1001 | No |
| 200 | -50 | 250 | No: cantidad no positiva |

No se conserva una regla independiente que impida todas las operaciones sobre una cuenta bloqueada, ni una validación completa del saldo inicial. No se añade una política de bloqueo distinta de la explicada.

**Precisión técnica sobre las referencias:** `get()` devuelve el array almacenado en el mapa. La variable `cuentaBuscar` se refiere a ese mismo array, de modo que modificar `cuentaBuscar[4]` cambia el registro existente. No hace falta crear otro array ni volver a ejecutar `put()` para actualizar esa posición.

### 9. Opción 5: mostrar las cuentas bloqueadas

Hay que recorrer todas las cuentas y mostrar únicamente las que cumplan la condición `saldo <= -1000`.

Como el mapa no se recorre por índices, se recuperan sus claves con `keySet()` o sus valores con `values()`. En este ejemplo se eligen los valores, porque cada valor ya contiene el registro completo.

#### 9.1. Introducción a `Iterator`

```java
import java.util.Iterator;
```

```java
public static void mostrarBloqueados() {
    Iterator<Object[]> listaBloqueados = listaCuentas.values().iterator();

    while (listaBloqueados.hasNext()) {
        Object[] cuenta = listaBloqueados.next();
        if ((Integer) cuenta[4] <= -1000) {
            mostrarDatos(cuenta);
        }
    }
}
```

| Elemento | Función |
|---|---|
| `listaCuentas.values()` | Permite acceder al conjunto de valores del mapa, es decir, a sus registros |
| `.iterator()` | Obtiene el iterador |
| `Iterator<Object[]>` | Define el tipo que se obtiene en cada iteración |
| `hasNext()` | Comprueba si queda un elemento por recorrer |
| `next()` | Recupera el siguiente elemento y avanza el iterador |

El iterador no almacena exclusivamente cuentas bloqueadas pese a su nombre: recorre todas y el `if` decide cuáles se muestran. No se debe llamar repetidamente a `hasNext()` esperando obtener una cuenta: devuelve un booleano. El audio confunde varias veces `hasNext()` con `next()`; aquí se reconstruye el recorrido de forma coherente.

También se menciona que podría recorrerse `values()` con un `for-each`:

```java
for (Object[] cuenta : listaCuentas.values()) {
    if ((Integer) cuenta[4] <= -1000) {
        mostrarDatos(cuenta);
    }
}
```

Para mostrar registros no hace falta alterar el mapa.

### 10. Opción 6: eliminar las cuentas bloqueadas

La lógica de selección es la misma que para mostrarlas: recorrer las cuentas, comprobar el saldo y eliminar únicamente las que cumplen la condición.

La demostración propone recuperar la clave desde la posición `1` del array y llamar a `listaCuentas.remove(clave)`. También se mencionan las dos formas de `remove` sobre mapas: por clave y por clave junto con el valor.

```java
// Patrón presente en el código original. NO utilizar como solución segura.
Iterator<Object[]> iterador = listaCuentas.values().iterator();
while (iterador.hasNext()) {
    Object[] cuenta = iterador.next();
    if ((Integer) cuenta[4] <= -1000) {
        listaCuentas.remove((Integer) cuenta[1]);
    }
}
```

> **Corrección técnica importante:** se afirma que se puede eliminar del mapa sin problema porque se itera sobre sus valores y se modifica otra estructura. En `HashMap`, `values()` es una vista respaldada por el mismo mapa, no una copia independiente. Eliminar directamente con `listaCuentas.remove(...)` mientras se usa ese iterador puede provocar `ConcurrentModificationException`. Esta afirmación oral no debe memorizarse como comportamiento válido.

La corrección mínima, identificada aquí como precisión técnica y no como código acreditado de la grabación, consiste en utilizar el propio iterador para eliminar el elemento actual:

```java
public static void eliminarBloqueados() {
    Iterator<Object[]> iterador = listaCuentas.values().iterator();
    while (iterador.hasNext()) {
        Object[] cuenta = iterador.next();
        if ((Integer) cuenta[4] <= -1000) {
            iterador.remove();
        }
    }
}
```

La diferencia está en **quién realiza el borrado**. `iterador.remove()` elimina el registro correspondiente al último `next()` mediante la operación prevista para la iteración. No es necesario pasarle la clave.

### 11. Evitar repetir código: reutilización y sobrecarga

Consultar, ingresar y retirar comparten la misma búsqueda y comprobación de titular y PIN. Se señala que puede extraerse un método común; también se propone conservar `buscarCuenta(int)` y sobrecargarlo con una firma diferente para recibir los demás datos.

La siguiente es una reconstrucción de esa propuesta. El código original confirma que no se llegó a implementar la sobrecarga: se repite la validación en los casos 2, 3 y 4.

```java
public static Object[] buscarCuenta(int numeroCuenta) {
    return listaCuentas.get(numeroCuenta);
}

public static Object[] buscarCuenta(int numeroCuenta, String titular, int pin) {
    Object[] cuenta = buscarCuenta(numeroCuenta);
    if (cuenta != null
            && cuenta[2].toString().equalsIgnoreCase(titular)
            && (Integer) cuenta[3] == pin) {
        return cuenta;
    }
    return null;
}
```

- El primer método solo comprueba la existencia de la clave. Sirve, por ejemplo, para evitar duplicados al abrir cuentas.
- El segundo comprueba existencia y coincidencia de los datos. Sirve para las operaciones de consulta, ingreso y retirada.

Ambos tienen el mismo nombre, pero diferente lista de parámetros. La sobrecarga se desarrolla posteriormente con los constructores.

### 12. Programa integrado: gestor bancario

#### 12.1. Código original del gestor bancario (`Main.java`)

Código facilitado por el alumno, conservado literalmente, incluidos comentarios, mensajes, erratas y errores lógicos. Esta es la implementación de referencia para reconocer lo que se desarrolló en clase.

```java
import java.util.HashMap;
import java.util.Iterator;
import java.util.Objects;
import java.util.Scanner;

public class Main {

    private static HashMap<Integer, Object[]> listaCuentas = new HashMap<>();
    private static int id = 1;

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int opcion;
        do {

            System.out.println("1. Abrir cuenta");
            System.out.println("2. Consultar cuenta");
            System.out.println("3. Ingresar saldo");
            System.out.println("4. Restirar saldo");
            System.out.println("5. Ver bloqueados");
            System.out.println("6. Eliminar bloqueados");
            System.out.println("7. Salir");
            System.out.println("Que quieres hacer");
            opcion = scanner.nextInt();
            switch (opcion) {
                case 1 -> {
                    System.out.println("Indica titular");
                    String titular = scanner.next();
                    System.out.println("Indica pin");
                    int pin = scanner.nextInt();
                    System.out.println("Indica saldo");
                    int saldo = scanner.nextInt();
                    int nCuenta = (int) (Math.random() * 9001) + 1000;
                    /*if(abrirCuenta(titular,saldo,pin,nCuenta)){
                        System.out.println("Cuenta abierta correctamente");
                    } else {
                        System.out.println("Fallo en el proceso");
                    }*/
                    System.out.println(abrirCuenta(titular, saldo, pin, nCuenta) ? "Cuenta abierta" : "Fallo en proceso");
                }
                case 2 -> {
                    System.out.println("Indica tu numero de cuenta");
                    int nCuenta = scanner.nextInt();
                    System.out.println("Indica titular");
                    String titular = scanner.next();
                    System.out.println("Indica pin");
                    int pin = scanner.nextInt();
                    System.out.println("Indica saldo");
                    Object[] cuentaBuscar = buscarCuenta(nCuenta);
                    if (cuentaBuscar != null && cuentaBuscar[2].toString().equalsIgnoreCase(titular)
                            && (Integer) cuentaBuscar[3] == pin) {
                        mostrarDatos(cuentaBuscar);
                    } else {
                        System.out.println("No existe ese nCuenta");
                    }
                }
                case 3 -> {
                    System.out.println("Indica tu numero de cuenta");
                    int nCuenta = scanner.nextInt();
                    System.out.println("Indica titular");
                    String titular = scanner.next();
                    System.out.println("Indica pin");
                    int pin = scanner.nextInt();
                    System.out.println("Indica saldo a ingresar");
                    int saldo = scanner.nextInt();
                    Object[] cuentaBuscar = buscarCuenta(nCuenta);
                    if (cuentaBuscar != null && cuentaBuscar[2].toString().equalsIgnoreCase(titular)
                            && (Integer) cuentaBuscar[3] == pin) {
                        if (saldo > 0) {
                            cuentaBuscar[4] = (Integer) cuentaBuscar[4] + saldo;
                        } else {
                            System.out.println("No se pueden ingresar saldo negativo");
                        }

                    } else {
                        System.out.println("No existe ese nCuenta");
                    }
                }
                case 4 -> {
                    System.out.println("Indica tu numero de cuenta");
                    int nCuenta = scanner.nextInt();
                    System.out.println("Indica titular");
                    String titular = scanner.next();
                    System.out.println("Indica pin");
                    int pin = scanner.nextInt();
                    System.out.println("Indica saldo a sacar");
                    int saldo = scanner.nextInt();
                    Object[] cuentaBuscar = buscarCuenta(nCuenta);
                    if (cuentaBuscar != null && cuentaBuscar[2].toString().equalsIgnoreCase(titular)
                            && (Integer) cuentaBuscar[3] == pin) {
                        if (saldo > 0 && ((Integer) cuentaBuscar[4] - saldo < -1000)) {
                            cuentaBuscar[4] = (Integer) cuentaBuscar[4] - saldo;
                        } else {
                            System.out.println("No se pueden ingresar saldo negativo");
                        }

                    } else {
                        System.out.println("No existe ese nCuenta");
                    }
                }
                case 5 -> {
                    mostrarBloqueados();
                }
                case 6 -> {
                    eliminarBloqueados();
                }
                case 7 -> System.out.println("Saliendo...");
            }

        } while (opcion != 7);
    }

    public static boolean abrirCuenta(String titular, int saldo, int pin, int nCuenta) {
        if (buscarCuenta(nCuenta) == null) {
            Object[] cuenta = new Object[]{id, nCuenta, titular, pin, saldo};
            id++;
            listaCuentas.put((Integer) cuenta[1], cuenta);
            System.out.println("Tu numero de cuenta es " + nCuenta);
            return true;
        }
        return false;

    }

    public static Object[] buscarCuenta(int nCuenta) {
        return listaCuentas.get(nCuenta);
    }

    public static void mostrarBloqueados() {
        Iterator<Object[]> listaBloqueados = listaCuentas.values().iterator();
        while (listaBloqueados.hasNext()) {
            Object[] cuenta = listaBloqueados.next();
            if ((Integer) cuenta[4] <= -1000) {
                mostrarDatos(cuenta);
            }
        }
    }

    public static void eliminarBloqueados() {
        Iterator<Object[]> listaBloqueados = listaCuentas.values().iterator();
        while (listaBloqueados.hasNext()) {
            Object[] cuenta = listaBloqueados.next();
            if ((Integer) cuenta[4] <= -1000) {
                listaCuentas.remove((Integer) cuenta[1]);
            }
        }
    }

    public static void mostrarDatos(Object[] cuenta) {
        System.out.println("Los datos de la cuenta son:");
        for (Object item : cuenta) {
            System.out.println(item);
        }
    }
}
```

#### 12.2. Revisión técnica del original

| Punto | Comportamiento del original | Corrección o aclaración |
|---|---|---|
| Número aleatorio | Multiplicador `9001` | Correcto: intervalo inclusivo 1000–10000. |
| Identificador | `id++` después de crear el registro y antes de `put()` | Coincide con el contador autoincremental explicado. |
| Titular | `toString().equalsIgnoreCase(titular)` | Ignora las diferencias entre mayúsculas y minúsculas. |
| Retirada | Saldo resultante `< -1000` | Condición invertida; para respetar el límite debe ser `>= -1000`. |
| Eliminar bloqueados | `listaCuentas.remove((Integer) cuenta[1])` durante el recorrido de `values()` | Puede producir `ConcurrentModificationException`; usar `listaBloqueados.remove()`. |
| Consulta | Imprime `Indica saldo` sin leerlo | Mensaje sobrante. |
| Reutilización | Repite autenticación en los tres `case` | La sobrecarga de `buscarCuenta` se propuso oralmente, no se implementó en el original. |
| Importación | `java.util.Objects` | No se utiliza en este código. |

**Prueba de la condición de retirada:** con saldo 500 y retirada 200, quedan 300. El original evalúa `300 < -1000` y rechaza la operación. Con saldo 0 y retirada 1001, quedan -1001; el original la acepta. Esto contradice el límite explicado. No es un error de sintaxis, sino de lógica.

**Prueba conceptual de la eliminación:** `values()` no crea una colección independiente. El iterador sigue vinculado a `listaCuentas`. Eliminar una asociación directamente desde el mapa puede invalidarlo; el propio `Iterator.remove()` permite eliminar el último elemento recuperado de forma segura.

#### 12.3. Versión didáctica corregida y reorganizada (`Banco.java`)

El siguiente ejemplo reúne los fragmentos anteriores en un programa coherente. Es una **reconstrucción didáctica**, no una copia del archivo original, que figura íntegro en el apartado 12.1. Se utiliza la sobrecarga sugerida al final de la explicación para evitar repetir validaciones, y se incorpora la corrección señalada de `Iterator.remove()`. Se conserva el retorno de fallo si se genera una clave repetida, sin inventar el bucle de regeneración que no quedó desarrollado.

```java
import java.util.HashMap;
import java.util.Iterator;
import java.util.Scanner;

public class Banco {
    private static HashMap<Integer, Object[]> listaCuentas = new HashMap<>();
    private static int id = 1;

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int opcion;
        do {
            System.out.println("1. Abrir cuenta");
            System.out.println("2. Consultar cuenta");
            System.out.println("3. Ingresar saldo");
            System.out.println("4. Retirar saldo");
            System.out.println("5. Mostrar bloqueados");
            System.out.println("6. Eliminar bloqueados");
            System.out.println("7. Salir");
            System.out.println("¿Qué quieres hacer?");
            opcion = scanner.nextInt();

            switch (opcion) {
                case 1: {
                    int numero = (int) (Math.random() * 9001) + 1000;
                    System.out.println("Titular:");
                    String titular = scanner.next();
                    System.out.println("PIN:");
                    int pin = scanner.nextInt();
                    System.out.println("Saldo inicial:");
                    int saldo = scanner.nextInt();
                    System.out.println(abrirCuenta(titular, saldo, pin, numero)
                            ? "Cuenta abierta correctamente" : "Fallo en el proceso");
                    break;
                }
                case 2:
                case 3:
                case 4: {
                    System.out.println("Número de cuenta:");
                    int numero = scanner.nextInt();
                    System.out.println("Titular:");
                    String titular = scanner.next();
                    System.out.println("PIN:");
                    int pin = scanner.nextInt();
                    Object[] cuenta = buscarCuenta(numero, titular, pin);
                    if (cuenta == null) {
                        System.out.println("Datos de cuenta incorrectos");
                    } else if (opcion == 2) {
                        mostrarDatos(cuenta);
                    } else {
                        System.out.println("Cantidad:");
                        int cantidad = scanner.nextInt();
                        if (opcion == 3) {
                            if (cantidad > 0) {
                                cuenta[4] = (Integer) cuenta[4] + cantidad;
                            } else {
                                System.out.println("Cantidad no válida");
                            }
                        } else {
                            int restante = (Integer) cuenta[4] - cantidad;
                            if (cantidad > 0 && restante >= -1000) {
                                cuenta[4] = restante;
                            } else {
                                System.out.println("No se puede retirar esa cantidad");
                            }
                        }
                    }
                    break;
                }
                case 5:
                    mostrarBloqueados();
                    break;
                case 6:
                    eliminarBloqueados();
                    break;
                case 7:
                    System.out.println("Saliendo");
                    break;
                default:
                    System.out.println("Opción no válida");
            }
        } while (opcion != 7);
    }

    public static boolean abrirCuenta(String titular, int saldo, int pin, int numeroCuenta) {
        if (buscarCuenta(numeroCuenta) != null) {
            return false;
        }
        Object[] cuenta = {id, numeroCuenta, titular, pin, saldo};
        id++;
        listaCuentas.put((Integer) cuenta[1], cuenta);
        System.out.println("Tu número de cuenta es: " + numeroCuenta);
        return true;
    }

    public static Object[] buscarCuenta(int numeroCuenta) {
        return listaCuentas.get(numeroCuenta);
    }

    public static Object[] buscarCuenta(int numeroCuenta, String titular, int pin) {
        Object[] cuenta = buscarCuenta(numeroCuenta);
        if (cuenta != null && cuenta[2].toString().equalsIgnoreCase(titular)
                && (Integer) cuenta[3] == pin) {
            return cuenta;
        }
        return null;
    }

    public static void mostrarDatos(Object[] cuenta) {
        for (Object item : cuenta) {
            System.out.println(item);
        }
    }

    public static void mostrarBloqueados() {
        Iterator<Object[]> iterador = listaCuentas.values().iterator();
        while (iterador.hasNext()) {
            Object[] cuenta = iterador.next();
            if ((Integer) cuenta[4] <= -1000) {
                mostrarDatos(cuenta);
            }
        }
    }

    public static void eliminarBloqueados() {
        Iterator<Object[]> iterador = listaCuentas.values().iterator();
        while (iterador.hasNext()) {
            Object[] cuenta = iterador.next();
            if ((Integer) cuenta[4] <= -1000) {
                iterador.remove();
            }
        }
    }
}
```

**Decisiones de reconstrucción:** se agrupan los `case 2`, `3` y `4` por compartir la lectura de datos, se delimitan bloques con llaves y se añade una rama de opción no válida. Estas son decisiones organizativas del ejemplo integrado, no líneas recuperadas de la pantalla. Se mantienen los importes enteros y `Scanner.next()` tal como aparecen en la explicación (este último lee un único token, no un nombre completo con espacios). No se añaden reglas bancarias ni validación de entradas que no constan en la grabación.

### 13. Cierre de colecciones: elegir según el problema

| Estructura | Característica central | Acceso |
|---|---|---|
| Array | Tamaño fijo, posiciones | `datos[i]` |
| Array multidimensional | Datos organizados en varias dimensiones | `datos[i][j]` |
| `ArrayList` | Lista dinámica indexada | `lista.get(i)` |
| `HashMap` | Mapa dinámico de claves y valores | `mapa.get(clave)` |

No se debe escoger siempre la colección que resulta más familiar: hay que utilizar la que se adapte a las operaciones requeridas.

Se recuerda que la clase `Arrays` proporciona utilidades para arrays, mientras que `Collections` proporciona utilidades para colecciones, y que los streams pueden simplificar determinadas operaciones.

Un `HashMap` no tiene un orden de recorrido garantizado como el de una lista. Se menciona la posibilidad de ordenar las claves o los valores por separado, pero no se desarrolla una implementación. No se presenta `Collections.sort(mapa)` como operación válida.

---

## Bloque II. Introducción a la programación orientada a objetos

*Primera transcripción, líneas 824–1848.*

### 14. Del código organizado en métodos a los objetos

Hasta ahora se ha trabajado principalmente con una clase que contiene `main`, variables y métodos estáticos. El programa va ejecutando instrucciones, decisiones, bucles y llamadas a métodos. La programación orientada a objetos (POO) permite organizar el código en tipos propios que representan las entidades que interesa gestionar.

El objetivo no es abandonar los conocimientos anteriores. Se seguirán utilizando `if`, `switch`, bucles, métodos, arrays y colecciones, pero distribuidos entre clases con responsabilidades diferentes.

### 15. Tipos primitivos y tipos complejos

Se repasa la diferencia entre valores primitivos y tipos de referencia, denominados «complejos» durante la explicación.

```java
int numero = 9;
double valor = 7.4;
boolean activo = true;

ArrayList<String> datos = new ArrayList<>();
Scanner scanner = new Scanner(System.in);
```

| Primitivos | Tipos complejos o de referencia |
|---|---|
| `int`, `double`, `float`, `boolean` | `String`, `Scanner`, arrays, `ArrayList`, `HashMap` |
| Guardan un valor primitivo | Permiten trabajar con objetos y, según el tipo, operaciones propias |
| Nombres de los tipos primitivos en minúscula | Los nombres de las clases se escriben convencionalmente con inicial mayúscula |

En la explicación se relacionan los objetos con sus datos y funciones, y se advierte de que pueden requerir más recursos que un primitivo. La elección depende de qué necesita hacer el programa, no únicamente de cuánto ocupa.

**Precisión técnica:** la descripción oral según la cual cada objeto guarda sus funciones en memoria es una simplificación. No debe interpretarse como que cada instancia contiene una copia independiente del código de todos sus métodos.

#### 15.1. Recordatorio de `new`

```java
ArrayList<String> lista = new ArrayList<>();
```

- `ArrayList<String>`: tipo de la variable.
- `lista`: nombre de la variable.
- `new`: crea una instancia.
- `ArrayList<>()`: invoca un constructor de ese tipo.

`String` se presenta como un caso habitual que permite escribir directamente un literal:

```java
String texto = "Hola";
```

Aunque también se puede utilizar `new String(...)`, en el ejemplo de un literal la creación explícita resulta redundante para la tarea.

Hasta este momento se han utilizado clases que Java ya proporciona, como `Scanner`, `String` o `HashMap`. El siguiente paso es construir clases propias.

### 16. Clase, objeto e instancia

Una **clase** define el modelo o molde de una entidad: qué características tiene y qué operaciones puede realizar. Un **objeto** es una instancia concreta de esa clase.

Ejemplo conceptual de los personajes de un videojuego: no hace falta definir una clase diferente para cada personaje. Se define un modelo común de personaje y se crean instancias con datos distintos, como nombre, aspecto y otras características. Todos disponen del comportamiento definido para ese tipo, pero sus datos y su estado pueden ser diferentes.

Ejemplo de estudiantes: todos pueden tener nombre, correo e identificador, pero cada estudiante tiene sus propios valores. Si el programa gestiona estudiantes, solo interesa modelar las características necesarias para esa gestión.

```text
Clase Coche (molde)
    atributos: marca, modelo, caballos, precio
    métodos: operaciones que realiza un coche
                    │
          ┌─────────┴──────────┐
          ▼                    ▼
      Objeto 1             Objeto 2
      Mercedes             Audi
      C300                 A5
      sus caballos         sus caballos
      su precio            su precio
```

No existe un conjunto obligatorio de atributos para representar cualquier coche. Depende del problema: un concesionario puede necesitar precio, marca y modelo; otro programa puede necesitar bastidor, póliza o un motor representado mediante otro objeto. El número de instancias que se pueden crear depende de los recursos disponibles.

### 17. Características de POO introducidas

#### 17.1. Polimorfismo

Se introduce como la posibilidad de tratar un elemento mediante distintos tipos. La analogía utilizada es una persona que puede considerarse madrileña, española o europea según la perspectiva. Se relaciona con la herencia y se anuncia también la implementación.

La explicación es introductoria: no se desarrolla todavía código con `extends`, `implements` ni una jerarquía de clases. No se deben estudiar como prácticas ya realizadas.

#### 17.2. Encapsulación

Se presenta como la idea de que cada objeto debe gestionar sus propios datos y controlar el acceso a ellos. Para ello se anuncia el uso de miembros `private`.

En la primera demostración práctica, sin embargo, los atributos se declaran `public` temporalmente para observar el acceso directo y la construcción de objetos. La encapsulación se desarrollará después; no se conserva una práctica completa de getters y setters en estas grabaciones.

### 18. Qué contiene una clase propia

Se distinguen dos funciones de las clases en el proyecto:

- Una clase de entrada, con `main`, desde la que se arranca el programa y se interactúa con el usuario.
- Clases que sirven de modelo para crear objetos, que no necesitan su propio `main`.

En los ejemplos se recomienda organizar las clases modelo en tres zonas:

| Zona | Función |
|---|---|
| Atributos | Datos que describen el objeto |
| Constructores | Inicialización de las nuevas instancias |
| Métodos | Comportamiento y operaciones del objeto |

La colocación habitual será atributos, constructores y métodos, aunque Java no exige ese orden textual para todos ellos. La clase modelo se utiliza desde otras clases mediante instancias; no se ejecuta de manera independiente con el botón de ejecutar un `main`.

**Importante:** en el modelo se empiezan a utilizar atributos y métodos de instancia, no `static` por defecto. Cada coche necesita su marca, modelo, caballos y precio particulares; no interesa que todos compartan esos valores como variables de clase.

### 19. Organización de proyectos: introducción a MVC

Se introduce el patrón **MVC** (*Model–View–Controller*) como criterio de organización del código. La explicación propone una adaptación sencilla para programas de consola:

| Parte | Responsabilidad descrita |
|---|---|
| Model | Clases que representan los objetos gestionados por la aplicación |
| View | Interacción con el usuario; en estos ejercicios, el menú de `main` |
| Controller | Clases que coordinan las operaciones y la lógica de la aplicación |

Estructura planteada para un proyecto de concesionario:

```text
src/
├── Main.java
├── model/
│   ├── Coche.java
│   ├── Motor.java       (ejemplo de modelo posible)
│   └── Empleado.java    (ejemplo de modelo posible)
└── controller/         (paquete previsto para más adelante)
```

No se implementa todavía una arquitectura MVC completa. La práctica crea el paquete `model` y una primera clase; `controller` queda anunciado como lugar para organizar la lógica en el futuro. La finalidad es facilitar la localización del código y su mantenimiento, evitando acumular todas las clases en la raíz.

---

## Bloque III. Primera clase propia: Coche

*Primera transcripción, líneas 1849–2171.*

### 20. Crear el paquete y la clase en IntelliJ

1. Crear o utilizar el proyecto de ejemplo.
2. Pulsar con el botón derecho sobre `src` y elegir `New > Package`.
3. Nombrar el paquete `model`.
4. Pulsar sobre `model` y elegir `New > Java Class`.
5. Nombrar la clase `Coche`.

```java
package model;

public class Coche {
    // Atributos
    // Constructores
    // Métodos
}
```

El paquete permite agrupar clases relacionadas. El archivo se llama `Coche.java` y el nombre de su clase pública debe coincidir con el del archivo. Se menciona que existen posibilidades de tener más clases en un archivo, pero no se desarrollan las clases anidadas.

### 21. Convenciones de nombres

- Los nombres de clase empiezan convencionalmente por mayúscula: `Coche`, `Persona`, `Empleado`.
- Si tienen varias palabras, cada palabra comienza por mayúscula: `CocheAntiguo`.
- Se utiliza el singular cuando la clase representa un solo objeto: `Coche`, no `Coches`.
- Una colección posterior de coches sí podría llamarse `coches`.

Se insiste en distinguir la convención de nombres de una limitación del compilador: una clase podría tener un nombre iniciado en minúscula, pero no sería la convención habitual del código Java.

### 22. Definir los atributos de un coche

El concesionario necesita cuatro datos: marca, modelo, caballos y precio. Se eligen en función del enunciado.

```java
package model;

public class Coche {
    public String marca, modelo;
    public int caballos;
    public double precio;
}
```

`marca` y `modelo` se pueden declarar juntos porque tienen el mismo tipo. También se podrían declarar en dos líneas separadas.

No se les asignan valores concretos en la declaración porque se quiere que la inicialización dependa de cómo se construya cada objeto. Durante esta introducción se recomienda asignar valores en los constructores.

**Precisión técnica:** Java sí permite inicializar un atributo en su declaración. La recomendación de no hacerlo aquí es una convención didáctica para trabajar los constructores, no una prohibición del lenguaje.

---

## Bloque IV. Constructores y sobrecarga

*Primera transcripción, líneas 2171–3741.*

### 23. Qué es un constructor y cómo se escribe

El constructor establece cómo se inicializa una nueva instancia. Su nombre debe coincidir exactamente con el de la clase y no lleva tipo de retorno, ni siquiera `void`.

```java
public Coche() {
}
```

| Parte | Función |
|---|---|
| `public` | Permite invocarlo desde otras clases con acceso a `Coche` |
| `Coche` | Nombre exacto de la clase |
| `()` | Parámetros; en este caso no hay ninguno |
| `{}` | Cuerpo que ejecuta la inicialización |

Se diferencia del método habitual que sí declara un tipo de retorno, aunque sea `void`.

```java
public Coche() {}       // Constructor
public void mostrar() {} // Método
```

**Precisión técnica:** un constructor no tiene tipo de retorno y no puede ser `static`. La expresión `new Coche()` produce una referencia al objeto creado; no es que el constructor tenga declarado un retorno de tipo `Coche`. La clase utiliza constructores públicos, pero Java también admite otros modificadores de acceso en constructores. La afirmación oral de que siempre han de ser públicos debe entenderse como la necesidad de poder instanciarlos desde `Main` en este ejercicio.

### 24. Constructor vacío implícito y constructor vacío explícito

Si una clase no declara ningún constructor, Java proporciona un constructor sin argumentos de forma implícita. Por ello se puede escribir:

```java
import model.Coche;

public class Main {
    public static void main(String[] args) {
        Coche ford = new Coche();
        Coche seat = new Coche();
        Coche volkswagen = new Coche();
    }
}
```

Aunque en `Coche.java` todavía no se haya escrito un constructor, las tres llamadas funcionan si no se ha declarado otro.

Al declarar un constructor propio con parámetros, Java deja de proporcionar el constructor vacío implícito. Si todavía se quiere crear coches sin argumentos, hay que declarar expresamente ese constructor:

```java
public Coche() {
}

public Coche(String marca, String modelo, int caballos, double precio) {
    // Inicialización
}
```

**Error observado en la demostración:** después de declarar el constructor de cuatro parámetros, las llamadas anteriores a `new Coche()` dejan de compilar. Al añadir el constructor vacío explícito vuelven a funcionar.

Se recomienda acostumbrarse a escribir el constructor vacío para disponer de esa forma de construcción y se anuncia que será útil al trabajar con herencia. No se afirma aquí que sea obligatorio en cualquier clase: solo debe existir si se pretende utilizar esa forma de instanciación o si el diseño lo necesita.

### 25. Valores por defecto de los atributos

Una instancia creada sin asignar valores explícitos a los atributos sigue teniendo esos atributos. No están ausentes; tienen los valores iniciales por defecto correspondientes a sus tipos.

| Atributo | Tipo | Valor inicial por defecto |
|---|---|---|
| `marca` | `String` | `null` |
| `modelo` | `String` | `null` |
| `caballos` | `int` | `0` |
| `precio` | `double` | `0.0` |

Para un atributo `boolean`, se recuerda que el valor por defecto es `false`.

```java
Coche ford = new Coche();
```

Llamar a la variable `ford` no implica que su marca sea `"Ford"`. El nombre identifica la variable que contiene la referencia; los datos internos dependen de cómo se inicialice el objeto.

**Precisión:** estos valores por defecto corresponden a campos de los objetos. No deben confundirse con variables locales de un método, que necesitan estar inicializadas antes de poder leerlas.

### 26. Constructor con parámetros

Se pretende poder crear un coche indicando sus características al construirlo.

```java
Coche mercedes = new Coche("Mercedes", "C300", 200, 20000);
```

El constructor correspondiente recibe los cuatro datos, en el orden de su firma:

```java
public Coche(String marca, String modelo, int caballos, double precio) {
}
```

Pero esta versión **todavía no asigna nada a los atributos**. Aunque reciba `"Mercedes"`, `"C300"`, `200` y `20000`, su cuerpo vacío no utiliza los parámetros y los atributos conservan sus valores por defecto.

En IntelliJ pueden aparecer ayudas visuales con los nombres de los parámetros antes de los argumentos. No forman parte del código que se escribe: Java utiliza la posición y el tipo de los argumentos.

### 27. Diferencia entre atributos y parámetros

Primero se muestra una solución con nombres diferentes para distinguir claramente los datos recibidos y las variables del objeto:

```java
public Coche(String marcaP, String modeloP, int caballosP, double precioP) {
    marca = marcaP;
    modelo = modeloP;
    caballos = caballosP;
    precio = precioP;
}
```

Cada parámetro aporta un dato que se guarda en el atributo correspondiente. Esta versión es explicativa; se introduce después la forma habitual de utilizar nombres iguales con `this`.

### 28. La palabra reservada `this`

Si los parámetros se llaman igual que los atributos, escribir `marca = marca;` no asigna la marca al objeto. Ambas referencias al nombre simple corresponden al parámetro local, que oculta el atributo.

```java
public Coche(String marca) {
    marca = marca; // No modifica el atributo del objeto.
}
```

La solución es utilizar `this` para referirse al objeto actual.

```java
public Coche(String marca, String modelo, int caballos, double precio) {
    this.marca = marca;
    this.modelo = modelo;
    this.caballos = caballos;
    this.precio = precio;
}
```

```text
this.marca = marca;
    │          │
    │          └── parámetro recibido
    └───────────── atributo del objeto actual
```

`this` no representa todos los coches de la clase. Representa la instancia que se está inicializando o sobre la que se ejecuta un método de instancia.

```java
Coche mercedes = new Coche("Mercedes", "C300", 200, 20000);
Coche audi = new Coche("Audi", "A5", 200, 30000);
```

Se usa el mismo constructor dos veces, pero se inicializan dos objetos independientes:

| Atributo | Mercedes | Audi |
|---|---|---|
| Marca | Mercedes | Audi |
| Modelo | C300 | A5 |
| Caballos | 200 | 200 |
| Precio | 20000.0 | 30000.0 |

Los valores anteriores corresponden a la fase de asignación directa, antes de introducir el procesamiento del precio.

### 29. Sobrecarga de constructores

Se pueden definir varios constructores de la misma clase si tienen firmas diferentes. Todos deben llamarse `Coche`.

```java
public Coche() {
}

public Coche(String marca, String modelo, int caballos, double precio) {
    this.marca = marca;
    this.modelo = modelo;
    this.caballos = caballos;
    this.precio = precio;
}

public Coche(String marca, String modelo, int caballos) {
    this.marca = marca;
    this.modelo = modelo;
    this.caballos = caballos;
}
```

| Llamada | Constructor seleccionado |
|---|---|
| `new Coche()` | Sin parámetros |
| `new Coche("Ford", "Focus", 200)` | Tres parámetros |
| `new Coche("Audi", "A5", 200, 30000)` | Cuatro parámetros |

La selección depende de los argumentos que se proporcionan y sus tipos. Esto permite construir un objeto con todos sus datos o solo con los que están disponibles. Si se declara el constructor que exige cuatro datos, esos cuatro parámetros no se vuelven opcionales automáticamente.

Ejemplo práctico: al concesionario puede llegar un coche del que aún no conoce el precio. Puede utilizar el constructor de tres parámetros y completar el precio más tarde. Mientras no se asigne, `precio` tendrá `0.0` en este ejemplo.

### 30. Qué es la firma y por qué hay sobrecargas inválidas

En la explicación se llama **firma** a la forma en que se identifican las variantes de los constructores o métodos, según sus parámetros.

Dos constructores como estos son incompatibles entre sí:

```java
// Ejemplo de conflicto; no declarar ambos.
public Coche(String marca, int caballos, double precio) { }
public Coche(String modelo, int caballos, double precio) { }
```

Aunque un parámetro se llame `marca` y el otro `modelo`, las dos firmas reciben `String`, `int`, `double` en el mismo orden. Al llamar a `new Coche("Ford", 150, 25000)`, Java no podría distinguir las dos declaraciones por el nombre de sus parámetros.

La demostración cambia el orden de los tipos para crear otra firma válida:

```java
public Coche(String marca, int caballos, double precio) {
    this.marca = marca;
    this.caballos = caballos;
    this.precio = precio;
}

public Coche(int caballos, String modelo, double precio) {
    this.caballos = caballos;
    this.modelo = modelo;
    this.precio = precio;
}
```

```java
Coche sinModelo = new Coche("Ford", 150, 25000);
Coche sinMarca = new Coche(150, "Focus", 25000);
```

Estas firmas se distinguen por el orden de los tipos. Se advierte que una solución de este estilo puede resultar complicada de entender y que no es una práctica habitual cuando la semántica no resulta clara.

**Regla:** los nombres de los parámetros no distinguen sobrecargas; el número, los tipos y su orden sí pueden hacerlo. Los constructores siempre comparten el nombre de la clase.

### 31. Valores distintos según el constructor utilizado

Se plantea que el concesionario establezca un precio de partida de `1000` euros cuando crea un coche sin proporcionar ningún dato.

```java
public Coche() {
    this.precio = 1000;
}
```

Este valor se asigna al ejecutar este constructor concreto. No modifica automáticamente el comportamiento de los otros constructores.

```java
public Coche(String marca, String modelo, int caballos) {
    this.marca = marca;
    this.modelo = modelo;
    this.caballos = caballos;
}
```

| Construcción | Marca | Modelo | Caballos | Precio |
|---|---|---|---:|---:|
| `new Coche()` | `null` | `null` | 0 | 1000.0 |
| `new Coche("Ford", "Focus", 200)` | Ford | Focus | 200 | 0.0 |

El coche de tres parámetros no recibe el precio de 1000 porque su constructor no lo asigna. El audio recalca precisamente esta distinción.

### 32. Los constructores pueden procesar información

Un constructor no está limitado a copiar los parámetros. Puede realizar operaciones, cálculos y decisiones antes de inicializar los atributos.

Primero se plantea añadir un margen del 20 % al precio:

```java
this.precio = precio * 1.2;
```

A continuación se propone que el margen dependa de los caballos del coche:

```java
public Coche(String marca, String modelo, int caballos, double precio) {
    this.marca = marca;
    this.modelo = modelo;
    this.caballos = caballos;

    if (caballos > 300) {
        this.precio = precio * 1.4;
    } else if (caballos > 200) {
        this.precio = precio * 1.2;
    } else {
        this.precio = precio * 1.1;
    }
}
```

| Caballos | Factor aplicado | Precio de entrada de 20.000 |
|---:|---:|---:|
| 350 | 1.4 | 28.000 |
| 250 | 1.2 | 24.000 |
| 200 | 1.1 | 22.000 |

Se comprueba primero la condición más restrictiva (`> 300`). Si se comprobara primero `> 200`, los coches con más de 300 caballos entrarían en esa rama y no llegarían a recibir el margen del 40 %.

Esta lógica se ejecuta únicamente cuando se invoca el constructor que contiene las condiciones. No se añade automáticamente a los constructores que reciben menos parámetros.

**Ambigüedad de la grabación:** en algunos ejemplos orales se atribuyen márgenes del 20 % o 40 % a coches cuyos caballos no se conservan con claridad. La tabla se calcula según las condiciones verbalizadas, no según esos ejemplos contradictorios. Tampoco se conserva la pantalla para verificar si se cambió algún dato antes de mostrar los resultados.

---

## Bloque V. Acceso a los atributos

*Segunda transcripción, líneas 1–15; a partir de ahí comienza una intervención ajena a Programación y no se recupera una continuación técnica fiable.*

### 33. Acceder a los atributos públicos de un objeto

Una vez creadas varias instancias, se introduce el acceso a sus atributos. Como de momento se declararon `public`, pueden consultarse desde `Main` mediante el operador punto.

```java
Coche mercedes = new Coche("Mercedes", "C300", 200, 20000);
Coche audi = new Coche("Audi", "A5", 200, 30000);

System.out.println(audi.precio);
System.out.println(mercedes.precio);
```

Cada expresión consulta el atributo de una instancia concreta. Que ambos objetos tengan un atributo llamado `precio` no significa que compartan su valor.

La segunda grabación se interrumpe justo cuando empieza esta demostración. No contiene un desarrollo docente posterior sobre encapsulación, getters, setters o métodos adicionales del coche.

### 34. Ejemplo integrado de la clase `Coche`

Reconstrucción de las variantes de constructores discutidas. Se conserva la declaración pública provisional de los atributos y la versión final verbalizada de los márgenes. Los constructores de marca sin modelo y modelo sin marca se incluyen para recordar la demostración de firmas diferentes; no son obligatorios para todo concesionario.

**`src/model/Coche.java`**

```java
package model;

public class Coche {
    public String marca, modelo;
    public int caballos;
    public double precio;

    public Coche() {
        this.precio = 1000;
    }

    public Coche(String marca, String modelo, int caballos, double precio) {
        this.marca = marca;
        this.modelo = modelo;
        this.caballos = caballos;
        if (caballos > 300) {
            this.precio = precio * 1.4;
        } else if (caballos > 200) {
            this.precio = precio * 1.2;
        } else {
            this.precio = precio * 1.1;
        }
    }

    public Coche(String marca, String modelo, int caballos) {
        this.marca = marca;
        this.modelo = modelo;
        this.caballos = caballos;
    }

    public Coche(String marca, int caballos, double precio) {
        this.marca = marca;
        this.caballos = caballos;
        this.precio = precio;
    }

    public Coche(int caballos, String modelo, double precio) {
        this.caballos = caballos;
        this.modelo = modelo;
        this.precio = precio;
    }
}
```

**`src/Main.java`**

```java
import model.Coche;

public class Main {
    public static void main(String[] args) {
        Coche seat = new Coche();
        Coche ford = new Coche("Ford", "Focus", 200);
        Coche mercedes = new Coche("Mercedes", "C300", 350, 20000);
        Coche audi = new Coche("Audi", "A5", 250, 30000);
        Coche sinModelo = new Coche("Volkswagen", 150, 15000);
        Coche sinMarca = new Coche(150, "Focus", 15000);

        System.out.println(seat.precio);
        System.out.println(ford.precio);
        System.out.println(mercedes.precio);
        System.out.println(audi.precio);
        System.out.println(sinModelo.modelo);
        System.out.println(sinMarca.marca);
    }
}
```

Los valores de caballos del Mercedes y el Audi se han escogido en este ejemplo integrado para ilustrar claramente los márgenes del 40 % y el 20 %, no como recuperación de las entradas exactas de la pantalla.

Salida esperada (puede aparecer alguna diferencia de representación decimal propia de `double`):

```text
1000.0
0.0
28000.0
36000.0
null
null
```

### 35. Relación entre el gestor bancario y el inicio de POO

En el gestor bancario, cada registro se representa mediante un `Object[]`, por lo que para consultar su saldo hay que conocer que ocupa la posición `4` y realizar un casting. Con las clases propias se empieza a modelar la información mediante atributos identificados por nombre. La sesión introduce ese cambio de organización a través del ejemplo `Coche`; todavía no convierte el gestor bancario a una clase `Cuenta`.

---

## Repaso final
### 1. Conceptos que debo saber explicar

1. Por qué utilizar `HashMap<Integer, Object[]>` para identificar cuentas por su número.
2. Diferencia entre la clave del mapa y los índices del array que contiene el registro.
3. Qué función tiene el contador autoincremental y por qué no utilizar `size()` como identificador.
4. Qué devuelven `get()` y el método `buscarCuenta()` cuando no hay una cuenta asociada.
5. Cómo evitar duplicar un número de cuenta y cómo interpretar el retorno booleano de la apertura.
6. Por qué los valores de un `Object[]` necesitan conversión al operar como números o cadenas.
7. Cómo combinar la búsqueda de una cuenta con la comprobación del titular y del PIN.
8. Por qué se comprueba `null` antes de acceder a los datos.
9. Qué condiciones permiten ingresar o retirar saldo y qué significa el umbral de `-1000`.
10. Cómo recorrer `values()` con `Iterator`, y diferencia entre `hasNext()` y `next()`.
11. Qué riesgo existe al eliminar directamente del mapa mientras se recorren sus valores; cómo distinguir la corrección técnica de la propuesta original.
12. Por qué extraer métodos para reutilizar búsquedas y validaciones.
13. Cómo escoger entre array, array multidimensional, lista y mapa según el problema.
14. Qué diferencia hay entre tipos primitivos y tipos de referencia.
15. Qué es una clase y qué es una instancia u objeto.
16. Qué significan los atributos, constructores y métodos.
17. Qué se introduce sobre polimorfismo y encapsulación, sin adelantar sus implementaciones.
18. Qué responsabilidades se atribuyen a model, view y controller en la organización propuesta.
19. Qué diferencia existe entre una clase con `main` y una clase modelo.
20. Qué hace `new`, cómo se invoca un constructor y por qué no lleva tipo de retorno.
21. Cuándo existe el constructor vacío implícito y cuándo debe escribirse explícitamente.
22. Qué valores por defecto reciben los atributos no inicializados explícitamente.
23. Diferencia entre parámetro y atributo; cómo se resuelve la coincidencia de nombres con `this`.
24. Cómo funciona la sobrecarga y por qué renombrar parámetros no genera otra firma.
25. Cómo afecta cada constructor al estado inicial del objeto y cómo puede ejecutar condiciones y cálculos.
26. Cómo acceder mediante el punto a un atributo público de una instancia.

### 2. Sintaxis que debo saber escribir

| Objetivo | Sintaxis |
|---|---|
| Declarar el mapa | `HashMap<Integer, Object[]> cuentas = new HashMap<>();` |
| Crear un registro | `Object[] cuenta = {id, numero, titular, pin, saldo};` |
| Insertar con su clave | `cuentas.put(numero, cuenta);` |
| Buscar por clave | `Object[] cuenta = cuentas.get(numero);` |
| Comprobar inexistencia | `cuenta == null` |
| Convertir un valor de `Object[]` | `(Integer) cuenta[4]` |
| Comparar el titular | `((String) cuenta[2]).equals(titular)` |
| Actualizar el saldo | `cuenta[4] = (Integer) cuenta[4] + cantidad;` |
| Seleccionar mensaje | `condicion ? "Correcto" : "Error"` |
| Crear iterador de valores | `Iterator<Object[]> it = cuentas.values().iterator();` |
| Comprobar siguiente elemento | `it.hasNext()` |
| Recuperar siguiente elemento | `Object[] cuenta = it.next();` |
| Borrado seguro mediante iterador (precisión técnica) | `it.remove();` |
| Declarar paquete | `package model;` |
| Importar clase propia | `import model.Coche;` |
| Declarar clase | `public class Coche { ... }` |
| Declarar atributo de instancia | `public String marca;` |
| Constructor sin parámetros | `public Coche() { }` |
| Constructor con parámetro | `public Coche(String marca) { this.marca = marca; }` |
| Crear instancia | `Coche coche = new Coche("Ford");` |
| Acceder a atributo público | `coche.marca` |

Importaciones del ejemplo bancario: `java.util.HashMap`, `java.util.Iterator` y `java.util.Scanner`.

### 3. Errores frecuentes mencionados u observados en clase

| Error | Causa o consecuencia | Qué recordar |
|---|---|---|
| Utilizar `size()` como identificador único | Al borrar registros, el tamaño disminuye | Contador independiente |
| Guardar una clave repetida sin comprobarla | Puede reemplazar una asociación existente | Buscar antes de insertar |
| Usar `cuenta[1]` directamente como clave tipada | Su tipo declarado es `Object` | Convertir a `Integer` o usar el parámetro entero |
| Sumar o restar directamente un `Object` | El tipo declarado no es numérico | Convertir a `Integer` antes de operar |
| Operar sin comprobar la cuenta o las credenciales | Puede consultarse una cuenta inexistente o incorrecta | Existencia, titular y PIN |
| Permitir cantidades no positivas | No cumple las condiciones de ingreso o retirada | `cantidad > 0` |
| Confundir los signos del límite de descubierto | Se permitirían o rechazarían operaciones equivocadas | Saldo resultante `>= -1000` |
| Repetir toda la validación en varios casos | Código duplicado | Extraer o sobrecargar el método de búsqueda |
| Confundir `hasNext()` y `next()` | No se obtiene el elemento esperado | Primero comprobar, después avanzar |
| Pensar que el nombre `ford` asigna la marca | La variable no inicializa los datos internos | Asignarlos en el constructor |
| Declarar un constructor con argumentos y seguir usando el vacío implícito | Deja de estar disponible | Declarar explícitamente el vacío si se necesita |
| Poner `void` en el constructor | Deja de ser un constructor | Mismo nombre de la clase, sin retorno |
| Recibir parámetros y no asignarlos | Los atributos mantienen sus valores por defecto | Inicializar en el cuerpo del constructor |
| Escribir `marca = marca` | El parámetro oculta al atributo | `this.marca = marca` |
| Sobrecargar cambiando solo nombres de parámetros | Firmas duplicadas | Diferenciar lista de tipos |
| Suponer que todos los constructores aplican el precio de 1000 | Cada cuerpo inicializa de forma diferente | Revisar qué constructor se llama |
| No importar `model.Coche` desde `Main` | No se reconoce el tipo en otra clase | Comprobar paquete e importación |

**Correcciones técnicas adicionales identificadas en la reconstrucción:** no interpretar el retorno de `HashMap.put` como el nuevo valor insertado; no modificar directamente el mapa mientras se recorre con un iterador de `values()`; no confundir las convenciones didácticas de constructores públicos e inicialización en constructores con requisitos universales de Java.

### 4. Puntos que la transcripción no conserva correctamente

- Se dispone del código original del gestor bancario facilitado posteriormente; no se dispone del proyecto completo ni de las capturas de IntelliJ de POO. Los ejemplos de POO siguen siendo reconstrucciones.
- El reconocimiento de voz deforma términos como `HashMap`, `Object[]`, `Integer`, `Scanner`, `switch`, `do-while`, `hasNext()`, `next()`, `this`, `main` y `Controller`. Se han normalizado según el contexto.
- La fórmula aleatoria no era clara en la grabación; el código original confirma `9001` y ambos extremos incluidos.
- Se plantea regenerar números de cuenta duplicados, pero el código original confirma que devuelve `false` sin regenerar automáticamente.
- El código original confirma las firmas del gestor y el incremento de `id` inmediatamente antes de `put()`.
- La comparación del descubierto se verbaliza con signos contradictorios; el original confirma `< -1000`. Se conserva esa condición y se explica por separado la corrección `>= -1000`.
- No queda establecida una política de bloqueo distinta del criterio de saldo ni una política completa de validación del saldo inicial.
- Se afirma de forma incorrecta que se puede modificar directamente el mapa durante una iteración de `values()`; se conserva la idea original y se separa la corrección técnica.
- El original confirma que la autenticación mediante sobrecarga queda como propuesta; se incluye únicamente en la versión reorganizada.
- Algunas afirmaciones generales sobre memoria de objetos, acceso a constructores e inicialización se expresan de forma simplificada. Se han distinguido las recomendaciones del ejercicio de las reglas del lenguaje.
- Los ejemplos de coches y los porcentajes finales no siempre coinciden con los caballos verbalizados. La reconstrucción usa las condiciones explícitas y entradas ilustrativas coherentes.
- La segunda grabación se interrumpe al empezar a mostrar atributos públicos. La mayor parte es una charla ajena a la asignatura y el final está deformado. No se han inventado explicaciones posteriores de getters, setters, herencia ni un controlador completo.

### Para orientar el estudio

Primero domina el razonamiento del banco: elegir estructura, buscar por clave, validar, modificar o recorrer. Después distingue clase de objeto y aprende a construir instancias con diferentes parámetros. La conexión entre ambos temas es aprender a representar los datos de forma organizada, no memorizar únicamente la sintaxis.
