# Programación DAM — Día 12: Programación orientada a objetos

> **Procedencia:** apunte derivado aportado al proyecto; no es una transcripción original. Los ejemplos, reconstrucciones y ampliaciones conservan las advertencias de la fuente.

### Fuentes y criterio de reconstrucción

- **Transcripción de clase:** `transcripciones_clase_12_poo.txt`, dos grabaciones (`primera grabación` y `segunda grabación`). Se presentan en ese orden porque la primera desarrolla el modelo `Coche` y termina anunciando la carrera, mientras que la segunda utiliza dicho modelo y termina con el ejercicio de asignaturas.
- **Código de clase facilitado:** `Coche.java`, `Main.java` y `MainCarrera.java`. Permite recuperar la sintaxis exacta y comprobar el comportamiento de la versión final. Los comentarios del código no siempre coinciden con sus instrucciones.
- **Apuntes oficiales del profesor facilitados previamente:** referencia separada para el temario general de POO (clases, objetos, visibilidad, encapsulación, herencia y polimorfismo). No se utilizan para completar lo que no se ha explicado en esta sesión.
- **Ejercicio pendiente:** enunciado de asignaturas, alumno y profesor facilitado por el usuario y explicado al final de la clase. Se conserva el diseño razonado en clase, sin resolver el ejercicio completo.

Cuando una explicación oral y el código final difieren, se indican ambas. Los ejemplos reconstruidos y las precisiones técnicas se identifican como tales, sin atribuirlos al profesor como código literal.

---

## PRIMERA PARTE — Encapsulación y funcionalidades del objeto Coche

### 1. Recuperación del trabajo anterior: objetos y constructores

La clase es el modelo que define las características y funcionalidades de un tipo de objeto. Cada instancia tiene sus propios atributos. El día anterior se había creado la clase `Coche` y distintos constructores.

```java
Coche ford = new Coche("Ford", "Focus", 200);
Coche seat = new Coche();
Coche vw = new Coche();
```

La llamada a un constructor determina cómo se inicializan los atributos de ese objeto. Una variable de tipo `Coche` permite acceder, mediante el operador punto, a sus miembros accesibles.

El profesor recuerda que, si se deja un atributo de instancia sin inicialización explícita, Java le asigna su valor por defecto:

| Tipo | Valor inicial por defecto |
|---|---|
| `String` u otro tipo de referencia | `null` |
| `int` | `0` |
| `double` | `0.0` |

Si el constructor asigna otro valor, prevalece esa asignación. Por ejemplo, el constructor vacío de `Coche` asigna `1000` a `precio`, aunque no se le indique marca, modelo ni caballos.

### 2. El problema de los atributos públicos

Hasta este momento se habían utilizado atributos públicos para aprender a acceder a los datos del objeto.

```java
// Ejemplo de la situación inicial
public double precio;
```

Si el atributo es público, un código externo que tenga acceso al objeto puede leerlo y modificarlo directamente:

```java
System.out.println(audi.precio);
audi.precio = 1000;
```

El profesor utiliza el ejemplo de un Audi cuyo precio es 33.000 euros: no debería poder modificarse arbitrariamente a 1.000 euros desde cualquier parte del programa.

También utiliza el ejemplo de una cuenta corriente: los datos pertenecen a su titular y, para obtenerlos, se le solicita acceso, en lugar de disponer de ellos libremente.

La idea fundamental es que **cada clase se encarga de gestionar sus propios datos**.

### 3. Encapsulación y modificadores de acceso

La encapsulación consiste en controlar el acceso al estado interno del objeto. Para ello, el profesor cambia los atributos de `Coche` de públicos a privados.

```java
private String marca, modelo;
private int cv;
private double precio;
```

| Modificador | Explicación dada en clase |
|---|---|
| `public` | Permite acceder a los miembros públicos desde otras partes del programa que tienen acceso al objeto. |
| `private` | Impide el acceso directo a los miembros desde otras clases como `Main`. |
| `protected` | Se menciona como otro modificador; se estudiará cuando se trabaje la herencia. |

Al cambiar los atributos a `private`, expresiones como `audi.precio` o `audi.cv` dejan de ser válidas desde `Main`. IntelliJ también deja de ofrecer esos atributos como miembros directamente accesibles.

Los atributos siguen existiendo y los métodos de la propia clase pueden acceder a ellos.

> Criterio del profesor: declarar los atributos como privados, salvo excepciones justificadas. `private` no evita que el objeto tenga datos: evita que otro código los manipule directamente.

### 4. Getters: consultar los datos del objeto

Un getter es un método que permite obtener el valor de un atributo.

```java
public double getPrecio() {
    return precio;
}
```

También puede escribirse `return this.precio;`.

- `public`: permite llamar al método desde fuera de la clase.
- `double`: tipo del dato que devuelve.
- `getPrecio`: nombre convencional del método.
- `()`: no requiere parámetros para devolver el precio actual.
- `return`: devuelve el valor al código que llamó al método.

Desde `Main`:

```java
System.out.println(audi.getPrecio());
```

El getter no tiene por qué limitarse a devolver un valor directamente. El profesor plantea que, si fuera necesario, podría validar las condiciones de acceso antes de proporcionar el dato. No se desarrolla un sistema de autorización completo.

### 5. Setters: modificar los datos del objeto

Un setter es un método que permite cambiar el valor de un atributo.

```java
public void setPrecio(double precio) {
    this.precio = precio;
}
```

- El método recibe el nuevo valor mediante un parámetro.
- `void` indica que no devuelve ningún dato.
- `this.precio` identifica el atributo del objeto que ejecuta el método.
- `precio`, sin `this`, identifica el parámetro recibido.

Desde `Main`:

```java
audi.setPrecio(21000);
```

#### 5.1. Diferencia entre atributo y parámetro: `this`

En la declaración `setPrecio(double precio)` el parámetro tiene el mismo nombre que el atributo. `this` permite diferenciarlos:

```java
this.precio = precio;
```

El atributo queda actualizado con el valor que llega al método. `this` se refiere al objeto actual, no a una clase distinta ni a todos los objetos de ese tipo.

El mismo mecanismo se utiliza en los constructores:

```java
public Coche(String marca, String modelo, int cv) {
    this.marca = marca;
    this.modelo = modelo;
    this.cv = cv;
    this.precio = 20000;
}
```

#### 5.2. Validar los cambios dentro del setter

Durante la demostración, el profesor establece una restricción: no permitir que el precio se reduzca arbitrariamente por debajo de un mínimo. En la explicación propone un precio mayor de 20.000 euros.

```java
// Reconstrucción de la validación explicada oralmente
public void setPrecio(double precio) {
    if (precio > 20000) {
        this.precio = precio;
    }
}
```

Si el Audi cuesta inicialmente 33.000:

- `setPrecio(1000)` no modifica su precio.
- `setPrecio(21000)` sí lo modifica.

**Discrepancia:** el profesor habla también de un mínimo de 20.000, lo que podría incluir exactamente 20.000; la condición oral «mayor de» corresponde a `>`. El código final facilitado contiene un setter simple, sin esta validación. Por tanto, en la versión final `setPrecio(1000)` sí cambia el precio. No se debe confundir la demostración con la implementación entregada.

#### 5.3. Diferencia fundamental entre getter y setter

| Getter | Setter |
|---|---|
| Consulta el dato | Cambia el dato |
| Suele devolver el tipo del atributo | Suele devolver `void` |
| Normalmente no recibe parámetros | Recibe el nuevo valor |
| `getPrecio()` | `setPrecio(double precio)` |

El profesor recomienda acostumbrarse a crear getters y setters para los atributos que se están trabajando. **Precisión técnica:** no es una obligación del lenguaje crear un setter para cada atributo; si no interesa permitir su modificación, puede omitirse. La validación también depende de las reglas del modelo.

### 6. Generar código automáticamente en IntelliJ

El IDE puede generar el código repetitivo de una clase.

#### 6.1. Getters y setters

1. Situar el cursor **dentro de la clase**, preferiblemente al final, antes de la llave de cierre.
2. Pulsar botón derecho → `Generate`.
3. Elegir `Getter`, `Setter` o `Getter and Setter`.
4. Seleccionar los atributos deseados (se pueden seleccionar varios con Shift).
5. Confirmar.

En la explicación también aparece el atajo `Alt + Insert` para abrir el menú Generate. Los atajos dependen del sistema y del mapa de teclado.

IntelliJ genera los métodos básicos. No añade por sí solo las validaciones particulares del ejercicio.

#### 6.2. Constructores

Mediante `Generate → Constructor` se pueden seleccionar los atributos que recibirán valores por parámetros. IntelliJ crea la firma y las asignaciones correspondientes.

Por ejemplo, puede generarse un constructor que solo reciba caballos y precio, o marca, caballos y precio.

Los constructores que contienen condiciones u operaciones particulares requieren que el programador añada esa lógica.

#### 6.3. Errores de ubicación y organización

No se puede declarar un método dentro de otro método ni fuera de las llaves de la clase. El menú Generate cambia según la posición del cursor. Aunque el IDE pueda insertar métodos en distintas posiciones dentro de la clase, conviene mantener un orden claro:

```text
Clase
    Atributos
    Constructores
    Métodos de funcionalidad
    Getters y setters
```

El profesor menciona otras opciones del IDE (`equals`, `hashCode`, `toString`, métodos sobrescritos, delegación, pruebas), sin desarrollarlas. También menciona Lombok y `@Data` como herramientas de automatización que se verán cuando se introduzca Maven. No se utilizan en los ejercicios de hoy.

### 7. Métodos de instancia: dotar al objeto de funcionalidad

Los atributos **cualifican** al objeto: indican cómo es o cuál es su estado. Los métodos le proporcionan **funcionalidad**: indican qué puede hacer.

Además de consultar y modificar atributos mediante getters y setters, un coche puede mostrar su ficha técnica, acelerar o frenar.

#### 7.1. Mostrar la ficha técnica

Código final:

```java
public void mostrarFichaTecnica() {
    String marca = this.marca == null ? "sin definir" : "marca = " + getMarca();
    System.out.println(marca);
    System.out.println("modelo = " + modelo);
    System.out.println("cv = " + cv);
    System.out.println("precio = " + precio);
    System.out.println("velocidad = " + velocidad);
    System.out.println("km = " + km);
}
```

Cada llamada utiliza los datos de la instancia correspondiente:

```java
ford.mostrarFichaTecnica();
audi.mostrarFichaTecnica();
```

Aunque ambos objetos ejecuten el mismo código, los resultados pueden ser distintos porque cada uno tiene sus propios atributos.

Si un objeto se construyó con el constructor vacío, mostrará la marca sin definir, modelo `null`, caballos `0`, precio `1000.0`, velocidad `0` y kilómetros `0`, si no se ha modificado posteriormente.

#### 7.2. Operador ternario para presentar una marca nula

```java
String marca = this.marca == null ? "sin definir" : "marca = " + getMarca();
```

La estructura es:

```java
condicion ? valorSiVerdadero : valorSiFalso
```

Si el atributo es `null`, se utiliza el texto `sin definir`. Si no lo es, se muestra la marca con su etiqueta.

La variable local `marca` no cambia el atributo `this.marca`. Solo sirve para presentar el resultado.

Durante la clase se intenta primero combinar el ternario con una concatenación directamente en la impresión. Se termina utilizando una variable local, que es lo que aparece en el código final. La expresión original fallida no se recupera con exactitud.

### 8. Preparar el modelo para una carrera de coches

Para realizar la carrera hacen falta dos atributos adicionales:

```java
private int km, velocidad;
```

Ambos empiezan en cero automáticamente, por lo que no hace falta asignarles cero en todos los constructores. Se generan sus getters y setters.

El profesor insiste en que, como criterio de trabajo de clase, si se desea inicializar un atributo con un valor específico se haga en los constructores. **No es una prohibición de Java** inicializar campos en su declaración.

| Elemento | Responsabilidad |
|---|---|
| `Coche` | Guardar sus datos, controlar su velocidad y kilómetros y proporcionar sus funcionalidades. |
| `Main` | Pedir datos al usuario, crear los coches y llamar a sus métodos. |
| Carrera | Coordinar las vueltas, los participantes y la clasificación. De momento se implementa en `MainCarrera`. |

El tiempo de carrera sería una característica de la carrera, no de cada coche en este planteamiento. El precio se conserva en el modelo, aunque no sea necesario para decidir el ganador.

### 9. Método `acelerar(int velocidad)`

El profesor pide implementar primero la funcionalidad de acelerar y probarla antes de avanzar.

#### 9.1. Requisitos

- Recibe la cantidad que se desea **incrementar** la velocidad, no la velocidad final.
- Si el coche tiene menos de 200 CV, su velocidad máxima es 250.
- Si tiene 200 CV o más, su velocidad máxima es 280 (frontera exacta confirmada por el código).
- Si se intenta superar el máximo, se muestra `el coche no da` y se fija la velocidad al límite correspondiente.
- Cada aceleración incrementa también los kilómetros recorridos.
- No devuelve un valor: modifica el estado del coche.

#### 9.2. Código final

```java
public void acelerar(int velocidad) {
    if (cv < 200 && (velocidad + this.velocidad) > 250) {
        System.out.println("el coche no da");
        this.velocidad = 250;
    } else if (cv >= 200 && (this.velocidad + velocidad) > 280) {
        System.out.println("el coche no da");
        this.velocidad = 280;
    } else {
        this.velocidad += velocidad;
    }

    this.km += (int) ((int) (Math.random() * 6) + velocidad * 0.2);
}
```

#### 9.3. Interpretación de las condiciones

`this.velocidad` es la velocidad actual del coche. El parámetro `velocidad` es lo que se desea sumar.

Primero se comprueba si el coche pertenece al grupo de menos de 200 CV y si la velocidad resultante supera 250. Después se comprueba el grupo de 200 CV o más con límite de 280. Si ninguna condición se cumple, se realiza la suma normal.

Ejemplos trabajados oralmente:

| Coche | Velocidad actual | Incremento solicitado | Resultado |
|---|---:|---:|---:|
| Audi, 199 CV | 0 | 50 | 50 |
| Audi, 199 CV | 50 | 20 | 70 |
| Audi, 199 CV | 70 | 100 | 170 |
| Audi, 199 CV | 170 | 50 | 220 |
| Audi, 199 CV | 220 | 31 | 250 |
| Mercedes, 400 CV | 220 | 31 | 251 |
| Mercedes, 400 CV | 251 | 30 | 280 |

Cada llamada conserva el estado alcanzado en la llamada anterior. No se reinicia la velocidad.

**Evolución durante la clase:** inicialmente se plantea rechazar la aceleración excesiva y conservar la velocidad anterior. El profesor decide después fijar el valor al máximo permitido. El código final refleja esta segunda opción.

#### 9.4. Cálculo de kilómetros

Inicialmente se propone sumar una cantidad aleatoria de 5 a 10 kilómetros:

```java
(int) (Math.random() * 6) + 5
```
Después se propone añadir un componente dependiente del 20 % de la velocidad para que el resultado no sea siempre del mismo rango.

En el código final:

```java
this.km += (int) ((int) (Math.random() * 6) + velocidad * 0.2);
```

El primer cast genera un entero de 0 a 5. A ese valor se añade el 20 % de `velocidad`, y la conversión exterior convierte el resultado a entero.

**Discrepancia importante:** oralmente el profesor habla del 20 % de la velocidad a la que circula el coche. Sin embargo, la versión entregada utiliza el parámetro `velocidad` (incremento solicitado), no `this.velocidad` (velocidad alcanzada). Por ejemplo, si el coche va a 100 y acelera 20, se suman entre 4 y 9 km, no entre 24 y 29. Para seguir el comportamiento exacto de la versión final hay que utilizar el parámetro. Cambiarlo por `this.velocidad` sería una modificación, no una copia del código de clase.

El incremento de kilómetros se encuentra fuera del `if/else if/else` porque se ejecuta en todos los casos, incluso cuando se alcanza el límite de velocidad.

**Precisión:** no se valida que el incremento sea positivo. Un valor negativo podría reducir la velocidad e incluso producir kilómetros negativos. La carrera evita ese caso porque solo envía incrementos positivos.

### 10. Método `frenar(int velocidad)`

#### 10.1. Requisitos

- Recibir cuánto se desea reducir la velocidad.
- No aceptar cantidades negativas de frenado.
- Si al restar se obtendría una velocidad inferior a cero, dejar la velocidad en cero.
- Incrementar los kilómetros recorridos en menor proporción que al acelerar.

#### 10.2. Código final

```java
public void frenar(int velocidad) {
    if (velocidad < 0) {
        System.out.println("No se pueden frenar velocidades negativas");
    } else {
        if ((this.velocidad - velocidad) <= 0) {
            this.velocidad = 0;
        } else {
            this.velocidad -= velocidad;
        }

        this.km += (int) (Math.random() * 6) + 2;
    }
}
```

#### 10.3. Casos de funcionamiento

| Velocidad actual | Frenado solicitado | Resultado | Kilómetros |
|---:|---:|---:|---|
| 30 | 10 | 20 | Aumentan |
| 30 | 29 | 1 | Aumentan |
| 30 | 30 | 0 | Aumentan |
| 30 | 40 | 0 | Aumentan |
| 30 | -4 | 30 | No cambian |

El primer `if` valida el parámetro. Si es negativo no se ejecuta ninguna de las modificaciones internas. Cuando el frenado es válido, el segundo `if` evita una velocidad negativa.

La expresión `this.velocidad - velocidad <= 0` tiene el mismo efecto que la versión con paréntesis, porque la resta se evalúa antes de la comparación. Los paréntesis facilitan la lectura.

En la versión final, los kilómetros aumentan entre **2 y 7**, ambos incluidos. En la explicación aparecen otros rangos provisionales (1–2, 1–5, 0–5 y el incremento mínimo de 2), pero la fórmula final es la referencia para reproducir el resultado.

El comentario del código «no puedo tener una velocidad de 0» es contradictorio con la implementación y la explicación: el coche sí puede quedar parado. Lo que se pretende impedir es una velocidad negativa.

### 11. Números aleatorios y conversiones de tipo

El profesor utiliza `Math.random()` para generar velocidades de aceleración, frenado y kilómetros.

`Math.random()` devuelve un valor de tipo `double` desde 0 incluido hasta 1 excluido. Para generar enteros dentro de un intervalo, se multiplica por la cantidad de enteros del rango y se suma el mínimo:

```java
(int) (Math.random() * (maximo - minimo + 1)) + minimo
```

| Expresión | Enteros posibles |
|---|---|
| `(int) (Math.random() * 6)` | 0 a 5 |
| `(int) (Math.random() * 6) + 5` | 5 a 10 |
| `(int) (Math.random() * 6) + 2` | 2 a 7 |
| `(int) (Math.random() * 41) + 10` | 10 a 50 |
| `(int) (Math.random() * 11) + 10` | 10 a 20 |

El cast debe aplicarse después de multiplicar. Si se escribe `(int) Math.random()` antes de multiplicar, el resultado es siempre cero.

Cuando una expresión mezcla enteros y decimales (por ejemplo, al calcular el 20 %), puede ser necesaria una conversión para obtener un entero. El código final de `acelerar` contiene dos conversiones: una para el aleatorio y otra para el resultado completo.

### 12. Probar los métodos antes de continuar

El profesor recuerda las fases de diseño, planificación, codificación, pruebas y despliegue. Insiste en trabajar de manera iterativa: no esperar a haber escrito todo el programa para comprobar si funciona.

```text
Diseñar → codificar una parte → probar → corregir/rediseñar → continuar
```

Prueba manual explicada en clase, reconstruida a partir de las llamadas descritas:

```java
Coche audi = new Coche("Audi", "a5", 199, 30000.0);
audi.acelerar(50);
audi.acelerar(20);
audi.acelerar(100);
audi.acelerar(50);
audi.acelerar(31);
audi.mostrarFichaTecnica();
```

Una vez comprobado el funcionamiento con valores conocidos, se puede sustituir una entrada fija por un valor introducido por el usuario.

```java
Scanner scanner = new Scanner(System.in);
System.out.println("A que velocidad quires acelerar");
int velocidad = scanner.nextInt();
mercedes.acelerar(velocidad);
mercedes.mostrarFichaTecnica();
```

También sería posible pasar directamente `scanner.nextInt()` al método. La separación importante es que **el Scanner se mantiene en `Main`, no dentro del modelo `Coche`**. La clase Coche recibe datos, los procesa y modifica su estado.

### 13. IntelliJ: varios puntos de entrada y configuraciones de ejecución

Una clase como `Coche` no tiene por qué contener `main`. No se ejecuta directamente como punto de entrada: se utiliza desde una clase que sí tenga el método principal.

El profesor explica cómo evitar tener que cambiar de archivo cada vez que se quiere ejecutar un programa:

1. Abrir el selector de ejecución que muestra `Current File`.
2. Seleccionar `Edit Configurations`.
3. Pulsar `+` y elegir `Application`.
4. Dar un nombre a la configuración, por ejemplo, `Campeonato F1`.
5. Seleccionar la clase que contiene el `main` deseado.
6. Aplicar y aceptar.

Se pueden crear varias configuraciones que apunten a distintos `main`, como uno de pruebas y otro de ejecución normal. El profesor crea también un ejemplo de `MainTest` que imprime un mensaje de pruebas. Más adelante se configurarán variables de entorno; no se desarrollan en esta sesión.

Organización del código facilitado:

```text
src/
├── Main.java             (pruebas y enunciado comentados)
├── MainCarrera.java      (ejecución de la carrera)
└── model/
    └── Coche.java        (datos y funcionalidades)
```

La clase `MainCarrera` importa `model.Coche` y `java.util.Scanner`.

---

## SEGUNDA PARTE — Hilos, excepciones y ejercicio de carrera

### 14. Introducción a los hilos de ejecución

El profesor explica que, cuando se ejecuta una aplicación, existe un hilo principal de ejecución. Utiliza como ejemplos las aplicaciones con interfaz gráfica, la presentación de información y la escucha de eventos (`listeners`), como pulsaciones de botones.

Si el hilo que atiende la interfaz se ocupa durante mucho tiempo de una tarea costosa, la aplicación puede parecer congelada hasta que termine dicha tarea. Pone ejemplos como operaciones de bases de datos, lectura o exportación de archivos y aplicaciones que dejan temporalmente de responder.

Para realizar tareas secundarias se introducen las palabras `Thread` y `Runnable`. La creación y gestión de hilos secundarios queda aplazada para más adelante.

**Precisión de alcance:** la explicación oral simplifica procesos e hilos. No debe interpretarse como que todo proceso solo puede renderizar y escuchar eventos, ni como que el `main` de toda aplicación Java es necesariamente su hilo de interfaz gráfica. Aquí interesa comprender que una tarea bloqueante detiene el hilo que la ejecuta.

### 15. Detener temporalmente la ejecución: `Thread.sleep()`

Para que la carrera no imprima todos los resultados de golpe, el profesor introduce:

```java
Thread.sleep(2000);
```

Suspende temporalmente el hilo que está ejecutando esa instrucción. El argumento se expresa en milisegundos:

- `2000`: dos segundos.
- `3000`: tres segundos.

No se crea un nuevo hilo y no termina el programa. Cuando finaliza la pausa, continúa la ejecución.

#### 15.1. Demostración con un bucle

Este es el ejemplo que se conserva comentado en `Main.java`:

```java
int i = 0;
while (true) {
    i++;
    Thread.sleep(2000);
    System.out.println("Ejecutando " + i);
    if (i == 10) {
        break;
    }
}
```

El contador se incrementa, el hilo espera dos segundos, se imprime el valor y se rompe el bucle cuando llega a 10.

El orden de las instrucciones determina si se produce una espera antes de la última impresión o después. En este código, la espera está antes de imprimir y de comprobar `break`. En la explicación oral se menciona una variante en la que el `break` evita la última espera; no coincide con la posición de `sleep` en el código entregado.

### 16. Introducción a las excepciones: `InterruptedException`

Al escribir `Thread.sleep(...)`, IntelliJ avisa de que se debe tratar o declarar una posible excepción. El profesor explica que ciertas operaciones pueden fallar por motivos externos al código, como accesos a archivos, conexiones a bases de datos o interrupciones de hilos.

Se mencionan dos formas de tratar estos problemas: gestionarlos en el lugar donde ocurren o delegar su tratamiento. En esta sesión se utiliza la segunda opción para no introducir todavía el manejo completo de excepciones.

IntelliJ ofrece la acción `Add exception to method signature`. La firma queda:

```java
public static void main(String[] args) throws InterruptedException {
    Thread.sleep(2000);
}
```

`throws InterruptedException` declara que el método puede propagar esa excepción. No es una instrucción que evite el fallo. El estudio detallado de las excepciones y de `try-catch` queda pendiente.

También se menciona que más adelante se trabajará el cierre automático de recursos mediante `try-with-resources`. El Scanner de la carrera se conserva sin cierre en el código de clase.

### 17. Ejercicio de carrera: enunciado inicial

Realizar una carrera entre dos coches reutilizando la clase `Coche`. No hay que volver a implementar su funcionalidad en el `main`.

1. Pedir por teclado la marca, el modelo y los caballos de cada participante.
2. Pedir el número de vueltas de la carrera.
3. En cada vuelta, cada coche acelera dos veces y frena una vez, con cantidades aleatorias. Mostrar velocidad y kilómetros de ambos participantes y hacer una pausa.
4. Al terminar la carrera, mostrar el ganador: el coche con más kilómetros recorridos.

El enunciado comentado en `Main.java` especifica aceleraciones entre 10 y 30 y frenadas entre 10 y 20. En la corrección se utilizan aceleraciones entre **10 y 50** y frenadas entre **10 y 20**. Esta última combinación es la que aparece en ambos bucles de `MainCarrera.java`.

No se debe reiniciar el estado de cada coche al empezar una nueva vuelta. Tampoco es necesario determinar un ganador de cada vuelta: se muestran los datos de ambos y se compara la distancia al final.

El profesor anuncia que más adelante se hará un campeonato con N coches. En esta sesión solo se implementan dos participantes.

### 18. Diseñar antes de programar: división del problema

El profesor insiste en que, a partir de este momento, no se debe comenzar a escribir código sin haber pensado qué tiene que hacer el programa. Descompone la carrera en problemas pequeños que ya sabemos resolver.

#### 18.1. Diagrama de flujo de la carrera inicial

Reconstrucción del flujo descrito en la transcripción:

```mermaid
flowchart TD
    A([Inicio]) --> B[Pedir datos y crear participante 1]
    B --> C[Pedir datos y crear participante 2]
    C --> D[Pedir número de vueltas]
    D --> E[Inicializar contador]
    E --> F{¿Quedan vueltas?}
    F -->|Sí| G[Acelerar dos veces y frenar una vez al coche 1]
    G --> H[Acelerar dos veces y frenar una vez al coche 2]
    H --> I[Mostrar velocidad y kilómetros de ambos]
    I --> J[Esperar e incrementar contador]
    J --> F
    F -->|No| K[Comparar kilómetros]
    K --> L[Mostrar ganador]
    L --> M([Fin])
```

El diagrama es una reconstrucción textual del razonamiento, no una copia de la imagen que dibujó el profesor.

#### 18.2. Relacionar cada paso con una herramienta conocida

| Problema pequeño | Herramienta Java |
|---|---|
| Pedir los datos | `Scanner`, `next()`, `nextInt()` |
| Repetir las preguntas para ambos participantes | `for` |
| Determinar a cuál corresponde cada conjunto de datos | `if/else` |
| Construir cada participante | `new Coche(...)` |
| Ejecutar las vueltas | `for` o `while` según la condición |
| Acelerar y frenar | Llamadas a métodos de instancia |
| Obtener un dato privado | Getter |
| Mostrar la clasificación | `System.out.printf(...)` |
| Pausar la ejecución | `Thread.sleep(...)` |
| Determinar el ganador | Comparación con `if` o ternario |

Esta descomposición permite abordar cada paso por separado y comprobarlo antes de continuar. Es el enfoque que el profesor denomina «divide y vencerás».

### 19. Crear los dos participantes a partir de los datos del usuario

Fragmento de `MainCarrera.java`:

```java
Scanner scanner = new Scanner(System.in);
Coche participante1 = null;
Coche participante2 = null;
for (int i = 0; i < 2; i++) {
    System.out.println("Indica la marca del participante " + (i + 1));
    String marca = scanner.next();
    System.out.println("Indica la modelo del participante " + (i + 1));
    String modelo = scanner.next();
    System.out.println("Indica los cv del participante " + (i + 1));
    int cv = scanner.nextInt();
    if (i == 0) {
        participante1 = new Coche(marca, modelo, cv);
    } else {
        participante2 = new Coche(marca, modelo, cv);
    }
}
```

#### 19.1. Diferencia entre `null` y un objeto vacío

En la demostración se consideran estas dos posibilidades:

```java
Coche participante1 = new Coche();
```

```java
Coche participante1 = null;
```

En la primera ya existe un objeto, inicializado por el constructor vacío. En la segunda solo existe una variable de referencia que todavía no apunta a ningún objeto.

El código final elige `null` porque el objeto se construirá después, cuando ya se disponga de los datos introducidos por teclado. No se puede invocar un método de instancia sobre esa referencia mientras siga siendo `null`.

#### 19.2. Evitar la repetición de código

Se utiliza un bucle de dos iteraciones para no duplicar las tres preguntas del Scanner.

- Con `i == 0`, se piden los datos del participante 1 y se crea su objeto.
- Con `i == 1`, se piden los datos del participante 2 y se crea otro objeto independiente.
- `i + 1` solo cambia el número que se muestra al usuario; no modifica el índice del bucle.

Las variables `marca`, `modelo` y `cv` se crean dentro del bloque del bucle y se utilizan como argumentos del constructor. Las referencias `participante1` y `participante2` se declaran fuera del bucle para que puedan utilizarse al empezar la carrera.

`next()` lee una palabra y `nextInt()` lee un entero. No se implementa una validación de entradas incorrectas en esta corrección.

### 20. Primera modalidad: carrera de un número fijo de vueltas

Se pregunta al usuario cuántas vueltas tendrá la carrera:

```java
System.out.println("Cuantas vueltas tiene la carrera");
int vueltas = scanner.nextInt();
```

Como se conoce el número de repeticiones, se utiliza un `for`. Este bloque se conserva comentado en el archivo final:

```java
for (int i = 0; i < vueltas; i++) {
    System.out.println("Vuelta " + (i + 1));
    participante1.acelerar((int) (Math.random() * 41) + 10);
    participante1.acelerar((int) (Math.random() * 41) + 10);
    participante1.frenar((int) (Math.random() * 11) + 10);
    participante2.acelerar((int) (Math.random() * 41) + 10);
    participante2.acelerar((int) (Math.random() * 41) + 10);
    participante2.frenar((int) (Math.random() * 11) + 10);
    System.out.println("Datos de la vuelta");
    System.out.printf("El coche1 velocidad: %d km: %d%n",participante1.getVelocidad(), participante1.getKm());
    System.out.printf("El coche2 velocidad: %d km: %d%n",participante2.getVelocidad(), participante2.getKm());
    Thread.sleep(3000);
}
```

Cada llamada a `Math.random()` calcula una cantidad nueva. Las aceleraciones y frenadas de ambos participantes son independientes.

#### 20.1. Mostrar los datos con `printf`
```java
System.out.printf("El coche1 velocidad: %d km: %d%n",
        participante1.getVelocidad(), participante1.getKm());
```

- `%d` representa un número entero.
- `%n` introduce un salto de línea.
- Los argumentos se sustituyen en el orden de los marcadores del formato.

Se utilizan getters porque los atributos `velocidad` y `km` son privados.

#### 20.2. ¿A qué clase pertenece la lógica de una vuelta?

Un alumno propone crear un método `vueltaCarrera()` dentro de `Coche`, que acelere dos veces y frene una vez.

El profesor considera que funcionaría, pero distingue responsabilidades: acelerar y frenar son funcionalidades del coche; dar una vuelta bajo las reglas del circuito pertenece a la carrera. Si existiera un modelo `Carrera`, sería razonable delegar esa coordinación en él. En esta sesión no se crea esa clase: la lógica de la carrera queda en `MainCarrera`.

### 21. Determinar el ganador y guardar una referencia

Primera opción discutida en clase:

```java
if (participante1.getKm() > participante2.getKm()) {
    System.out.printf("Ganador el p1");
} else {
    System.out.printf("Ganador el p2");
}
```

La versión final utiliza un operador ternario:

```java
Coche ganador = participante1.getKm() > participante2.getKm()
        ? participante1 : participante2;
System.out.println("Los datos del ganador son " + ganador.getModelo());
```

La condición se evalúa una vez. Si el primer participante ha recorrido más kilómetros, `ganador` recibe su referencia. En caso contrario, recibe la referencia al segundo.

**No se crea un tercer coche.** No aparece `new`. La variable `ganador` apunta a uno de los dos objetos ya existentes, por lo que podemos consultar sus datos con los getters habituales.

```text
participante1 ─────► objeto Coche 1
                         ▲
                      ganador (si gana el 1)

participante2 ─────► objeto Coche 2
```

El profesor decide no tratar el empate. Por tanto, en caso de igualdad, el ternario asigna el segundo participante a `ganador`. Esta es una simplificación del ejercicio, no una detección de empates.

### 22. Segunda modalidad: carrera por distancia y vueltas extra

Se modifica el enunciado: además del número de vueltas previstas, se introduce una distancia objetivo para la carrera.

```java
System.out.println("Cuantos km tiene la carrera");
int kmCarrera = scanner.nextInt();
```

La idea es que la carrera no termine hasta que al menos uno de los participantes alcance la distancia del circuito. Si ninguno ha alcanzado la distancia al terminar las vueltas previstas, se realizan vueltas extra.

Ahora no se conoce de antemano el número real de vueltas. Se sustituye el `for` por un `do-while`, porque debe ejecutarse al menos una vuelta antes de comprobar si algún coche ha llegado al objetivo.

#### 22.1. Código final de las vueltas

```java
int numeroVuelta = 1;
do {
    System.out.println("Vuelta " + (numeroVuelta));
    participante1.acelerar((int) (Math.random() * 41) + 10);
    participante1.acelerar((int) (Math.random() * 41) + 10);
    participante1.frenar((int) (Math.random() * 11) + 10);
    participante2.acelerar((int) (Math.random() * 41) + 10);
    participante2.acelerar((int) (Math.random() * 41) + 10);
    participante2.frenar((int) (Math.random() * 11) + 10);
    System.out.println("Datos de la vuelta");
    System.out.printf("El coche1 velocidad: %d km: %d%n", participante1.getVelocidad(), participante1.getKm());
    System.out.printf("El coche2 velocidad: %d km: %d%n", participante2.getVelocidad(), participante2.getKm());
    numeroVuelta++;
    Thread.sleep(3000);
    if(numeroVuelta>vueltas){
        System.out.println("Vuelta extra");
    }
}while (participante1.getKm()<kmCarrera && participante2.getKm() < kmCarrera);
```

Se declara un contador fuera del bucle porque ya no existe la variable `i` del `for`. Comienza en 1 y aumenta tras mostrar los datos de la vuelta.

#### 22.2. Por qué la condición utiliza `&&` y no `||`

La carrera continúa mientras **ninguno** de los participantes haya llegado a la distancia establecida.

```java
participante1.getKm() < kmCarrera && participante2.getKm() < kmCarrera
```

Ejemplo que utiliza el profesor: distancia de carrera de 50 km; un coche recorre 51 y el otro 49.

| Coche 1 | Coche 2 | `coche1 < 50` | `coche2 < 50` | `&&` | ¿Repite? |
|---:|---:|---|---|---|---|
| 40 | 45 | true | true | true | Sí |
| 51 | 49 | false | true | false | No |
| 49 | 51 | true | false | false | No |
| 50 | 50 | false | false | false | No |

Con `||`, la carrera seguiría mientras al menos un participante no hubiera llegado al objetivo, lo que obligaría a esperar a ambos. Por eso el profesor cambia el OR inicial por AND durante la explicación.

#### 22.3. Comportamiento exacto de las vueltas extra

En el código final, el número de vueltas inicialmente previsto no se utiliza como condición de finalización. Solo determina cuándo se imprime el aviso de `Vuelta extra`.

Por ejemplo, con cuatro vueltas previstas y una distancia de 700 kilómetros, se siguen ejecutando vueltas mientras ambos coches estén por debajo de 700. Las vueltas posteriores a la cuarta se anuncian como extra.

**Matices de la implementación:**

- Si algún coche alcanza la distancia antes de completar las vueltas previstas, la carrera termina en ese momento. No se impone un mínimo de vueltas.
- El aviso de vuelta extra se imprime después de incrementar el contador y antes de evaluar la condición del `do-while`. Por ello puede aparecer un aviso de vuelta extra incluso si no llega a ejecutarse esa vuelta.
- No se comprueba la distancia después de cada aceleración o frenado, sino al terminar cada vuelta. Si ambos superan la distancia en la misma vuelta, gana el de mayor kilometraje final (o el segundo si empatan).

Son observaciones sobre el comportamiento del código entregado; no se modifican las instrucciones originales.

---

## TERCERA PARTE — Relaciones entre clases y diseño UML

### 23. Ejercicio planteado al final de la clase: asignaturas

El profesor presenta un nuevo ejercicio que se debe realizar después de clase y cuya corrección se anuncia para la siguiente sesión. Antes de programarlo, desarrolla su diseño mediante un diagrama de clases.

La novedad es que un atributo ya no tiene por qué ser un tipo primitivo o una clase de Java como `String`: también puede ser una clase que nosotros mismos hayamos definido.

### 24. Diagrama de flujo frente a diagrama de clases

| Diagrama | Qué representa | Pregunta que responde |
|---|---|---|
| Diagrama de flujo | Orden de ejecución, decisiones, repeticiones | ¿Qué pasos debe realizar el programa? |
| Diagrama de clases | Clases, atributos, métodos y relaciones | ¿Qué componentes necesita el programa y cómo colaboran? |

El profesor compara el diagrama de clases con los modelos que se realizan en bases de datos. Recomienda utilizarlo antes de escribir Java, porque facilita descubrir qué objetos necesitamos, de qué tipos son sus atributos y cómo llegamos de un objeto a otro.

### 25. Cómo realizar el diagrama de clases según la explicación de clase

Se dibuja un rectángulo por cada clase, dividido en tres zonas:

```text
┌──────────────────────┐
│ Nombre de la clase   │
├──────────────────────┤
│ Atributos            │
├──────────────────────┤
│ Constructores        │
│ Getters y setters    │
│ Otros métodos        │
└──────────────────────┘
```

El profesor utiliza el guion para marcar atributos privados y describe el tipo de cada atributo. En las operaciones se indica qué información necesitan y qué devuelven. Los constructores se incluyen junto con los demás métodos del diagrama, aunque en Java se distinguen de ellos y no declaran tipo de retorno.

#### 25.1. Orden para diseñar las clases

El ejercicio tiene tres clases de modelo: `Asignatura`, `Alumno` y `Profesor`.

El orden recomendado no es arbitrario. Se comienza por la clase que no necesita otras clases propias para definir sus atributos ni sus operaciones en este ejercicio.

```text
1. Asignatura: no depende de Alumno ni Profesor.
2. Alumno: necesita objetos Asignatura.
3. Profesor: necesita recibir un Alumno para ejecutar sus métodos.
4. Entrada/Main: crea los objetos y coordina las llamadas.
```

El profesor considera que el `main` es el punto de entrada y no lo incluye entre las tres clases de modelo que está dibujando. Técnicamente `Main` o `Entrada` sigue siendo una clase Java, pero no es un modelo de datos de este ejercicio.

### 26. Clase `Asignatura`: diseño explicado en clase

Una asignatura guarda un identificador y una nota. Se crea inicialmente con un identificador, no con una calificación ya asignada.

| Elemento | Tipo o firma |
|---|---|
| Identificador | `int` |
| Nota o calificación | `double` |
| Constructor vacío | Recomendado por el profesor |
| Constructor con identificador | Recibe un `int` |
| Getter de nota | Devuelve `double` |
| Setter de nota | Recibe `double`, no devuelve nada |
| Getter de identificador | Devuelve `int` |

El enunciado original pide getters y setter de calificación. En el diseño oral el profesor también menciona hacer lo mismo para el identificador, es decir, su getter y setter. Se conserva esa diferencia. Un setter de identificador no es un requisito explícito del enunciado aportado por el usuario.

Como el atributo de nota es `double`, empieza en `0.0` si no se le asigna un valor distinto durante la construcción.

### 27. Clase `Alumno`: un objeto que contiene referencias a otros objetos

Cada alumno tiene tres atributos de tipo `Asignatura`. No son tres números, aunque los identificadores de las asignaturas sí sean enteros.

```text
Alumno
    a1: Asignatura ───► objeto Asignatura
    a2: Asignatura ───► objeto Asignatura
    a3: Asignatura ───► objeto Asignatura
```

La relación se expresa en clase como «un alumno tiene tres asignaturas». Se trabaja con tres atributos individuales, no con arrays, listas ni una cantidad variable de asignaturas.

#### 27.1. Dos formas de inicializar los atributos de Alumno

El enunciado solicita dos constructores:

- Uno recibe tres objetos de tipo `Asignatura` ya creados. Se asignan sus referencias a los atributos correspondientes.
- Otro recibe tres identificadores de tipo `int`. El constructor debe crear internamente las tres asignaturas usando el constructor de `Asignatura` que recibe su identificador.

El profesor vuelve a recomendar conservar un constructor vacío explícito al añadir constructores con parámetros.

La segunda forma es la novedad que debe razonarse: recibir un entero no significa que el atributo `a1` sea un entero. Hay que utilizarlo para crear el objeto cuyo tipo realmente necesita `a1`.

Si se emplea un constructor vacío y no se inicializan las asignaturas dentro de él, los tres atributos de referencia tendrán inicialmente `null`. El constructor vacío no crea automáticamente los objetos internos.

#### 27.2. Getters y setters de tipos propios

El getter de una asignatura del alumno devuelve un objeto de tipo `Asignatura`, no su identificador ni su nota.

El setter recibe un objeto de tipo `Asignatura` y permite reemplazar la referencia guardada en el atributo correspondiente.

En clase se describe el getter y setter de la primera asignatura como ejemplo; habría que repetir la estructura para las tres.

### 28. Clase `Profesor`: una clase que proporciona funcionalidades

En este ejercicio el profesor no necesita atributos. Sus dos responsabilidades son:

| Método | Parámetro | Resultado |
|---|---|---|
| `ponerNotas` | Un objeto `Alumno` | Modifica las calificaciones de sus tres asignaturas; no devuelve un dato. |
| `calcularMedia` | Un objeto `Alumno` | Devuelve la media de sus tres notas como `double`. |

No hace falta guardar el alumno como atributo de `Profesor`, porque se recibe al ejecutar cada método. La existencia de un parámetro de tipo `Alumno` no significa que un objeto `Profesor` posea un atributo de ese tipo.

El profesor explica que el modelo es una simplificación del mundo real. En un sistema mayor, un profesor podría estar relacionado con asignaturas y listas de alumnos, pero no se implementa en este ejercicio.

Como no se necesitan otros constructores en `Profesor`, puede utilizarse el constructor vacío implícito de Java. Se recuerda la regla anterior: si se declara otro constructor, Java deja de proporcionar el constructor implícito.

### 29. Acceso encadenado a los objetos

El profesor explica que, si un método recibe un alumno, puede acceder a sus asignaturas mediante los getters del alumno. Una vez obtenida una asignatura, puede utilizar los métodos de esa asignatura para consultar o cambiar su nota.

```text
Alumno → getter de la asignatura → Asignatura → getter/setter de la nota
```

La secuencia equivale a realizar dos operaciones consecutivas sobre dos objetos distintos. Es importante distinguir qué devuelve cada método: el getter del alumno devuelve una asignatura, y el getter de esa asignatura devuelve una nota.

Para asignar una calificación hay que utilizar el setter de la nota, no su getter. Para calcular la media hay que recuperar las tres notas, sumarlas y dividirlas entre tres.

El ejercicio no requiere que `Alumno` gestione por sí mismo el cálculo de la media. El enunciado asigna esa responsabilidad a `Profesor`.

### 30. Relaciones entre clases y visibilidad del diseño

Representación simplificada de las relaciones discutidas, no reproducción literal del dibujo original:

```mermaid
classDiagram
    class Asignatura {
        -int identificador
        -double nota
    }
    class Alumno {
        -Asignatura a1
        -Asignatura a2
        -Asignatura a3
    }
    class Profesor {
        +ponerNotas(Alumno alumno) void
        +calcularMedia(Alumno alumno) double
    }
    Alumno --> "3" Asignatura : tiene
    Profesor ..> Alumno : utiliza
```

- Alumno tiene tres referencias a objetos `Asignatura`.
- Profesor utiliza un `Alumno` como parámetro de sus métodos.
- No hay una relación de herencia entre las tres clases.

La multiplicidad `3` y la flecha discontinua son una forma de representar el diseño con notación UML; el audio no permite comprobar qué flechas concretas dibujó el profesor. No se atribuye al profesor una explicación detallada de agregación o composición, que no aparece desarrollada en esta sesión.

---

## EJERCICIO PENDIENTE — Modelar asignaturas, alumno y profesor

**Estado: pendiente de realizar y corregir. No se incluye la implementación completa.**

### Enunciado

Modela asignaturas de un alumno y un profesor que pone notas y calcula la media.

- **Asignatura:** identificador, calificación; constructor con id; getters y setter de calificación.
- **Alumno:** tres `Asignatura`; constructores con tres objetos `Asignatura` o con tres identificadores.
- **Profesor:** `ponerNotas(Alumno)` asigna calificaciones aleatorias; `calcularMedia(Alumno)` devuelve `double`.
- **Entrada:** crear tres asignaturas, un alumno y un profesor; poner notas y mostrar las notas y la media.

Ejemplo facilitado:

```text
Entrada
Asignaturas: 101, 102, 103
Acción: Profesor pone notas aleatorias

Salida
Notas: 101→7.5  102→6.0  103→8.0
Media del alumno: 7.17
```

Las calificaciones de la salida son un ejemplo de valores aleatorios, no valores fijos que deban escribirse en el programa. El enunciado no especifica una fórmula concreta para generar notas decimales ni el mecanismo de redondeo o formateo de la media. La transcripción oral habla de introducir los identificadores por teclado. El código de este ejercicio todavía no se ha facilitado.

### Antes de programar

1. Dibuja las tres clases y separa atributos de métodos.
2. Determina los tipos de los atributos.
3. Anota qué constructores exige el enunciado y qué deben inicializar.
4. Identifica qué métodos necesitan recibir argumentos y qué tipo de dato deben devolver.
5. Dibuja la relación de Alumno con Asignatura y la dependencia de Profesor con Alumno.
6. Piensa qué pasos necesita `Entrada` para crear los objetos, asignar las notas y mostrar la media.
7. Implementa y prueba cada clase antes de pasar a la siguiente.

El diseño comentado por el profesor se encuentra en los apartados 23–30. No se anticipa el código de los constructores de Alumno ni el cuerpo de los métodos de Profesor.

---

## ANEXO — Código de referencia y contraste de fuentes

### A. Constructores de `Coche.java` conservados en la versión final

```java
public Coche() {
    this.precio = 1000;
}

public Coche(String marca, String modelo, int cv, double precio) {
    this.marca = marca;
    this.modelo = modelo;
    this.cv = cv;
    if (cv > 300) {
        this.precio = precio * 1.4;
    } else if (cv > 200) {
        this.precio = precio * 1.2;
    } else {
        this.precio = precio * 1.1;
    }
}

public Coche(String marca, String modelo, int cv) {
    this.marca = marca;
    this.modelo = modelo;
    this.cv = cv;
    this.precio = 20000;
}

public Coche(String marca, int cv, double precio) {
    this.marca = marca;
    this.cv = cv;
    this.precio = precio;
}

public Coche(int cv, String modelo, double precio) {
    this.modelo = modelo;
    this.cv = cv;
    this.precio = precio;
}
```

La clase conserva la sobrecarga de constructores de la sesión anterior y añade modificaciones. Dos constructores pueden tener el mismo número de parámetros si sus tipos y orden permiten distinguirlos. No pueden distinguirse únicamente por el nombre de los parámetros.

El constructor de tres parámetros fija el precio en 20.000 en el código final; no queda en cero, aunque un comentario de `Main.java` indique `precio=0.0`. El constructor de cuatro parámetros aplica los incrementos de precio de la sesión anterior.

El comentario `public void nombre(){}` junto a los constructores del código facilitado no representa una firma válida de constructor: los constructores no llevan `void` ni otro tipo de retorno.

### B. Getters y setters completos de `Coche.java`

```java
public String getMarca() {
    return marca;
}
public void setMarca(String marca) {
    this.marca = marca;
}
public String getModelo() {
    return modelo;
}
public void setModelo(String modelo) {
    this.modelo = modelo;
}
public int getCv() {
    return cv;
}
public void setCv(int cv) {
    this.cv = cv;
}
public double getPrecio() {
    return precio;
}
public void setPrecio(double precio) {
    this.precio = precio;
}
public int getKm() {
    return km;
}
public void setKm(int km) {
    this.km = km;
}
public int getVelocidad() {
    return velocidad;
}
public void setVelocidad(int velocidad) {
    this.velocidad = velocidad;
}
```

Son los métodos de la versión final, sin añadir validaciones. Se han agrupado y espaciado para facilitar el estudio. Las otras funcionalidades de la clase se conservan en los apartados 7, 9 y 10.

### C. Resumen de las discrepancias detectadas

| Tema | Explicación oral o comentario | Código final y precisión |
|---|---|---|
| Precio mínimo | Setter con validación de 20.000 | Setter final sin validación |
| Constructor de tres argumentos | Comentario con precio 0.0 | Asigna 20.000 |
| Constructor de cuatro argumentos | Comentarios con precios base | El constructor aplica recargos |
| Caballos en comentarios de Main | Algunos valores no coinciden con los argumentos | Se utilizan los valores pasados al constructor |
| Umbral de velocidad máxima | Se habla de más/menos de 200 CV | `< 200` y `>= 200` |
| Aceleración excesiva | Primero conservar velocidad anterior | Finalmente fija 250 o 280 |
| Kilómetros al acelerar | 20 % de la velocidad de circulación | 20 % del parámetro de incremento |
| Kilómetros al frenar | Rangos provisionales diversos | 2–7 inclusive |
| Velocidad cero | Comentario dice que no se permite | `frenar` sí deja el coche a cero |
| Aceleración aleatoria de carrera | 10–30 en enunciado comentado | 10–50 en el bucle final |
| Pausa en el contador | Se describe evitar la última espera | `sleep` se ejecuta antes del `break` en el ejemplo comentado |
| Vueltas mínimas | Se habla de vueltas previstas | Solo la distancia determina cuándo termina el bucle final |
| Empates | Se supone que no existen | En empate se selecciona al participante 2 |

### D. Referencia docente complementaria ya facilitada

Los apuntes oficiales del profesor incluyen también clases, paquetes, objetos, métodos, encapsulación, herencia (`extends`), superclases, subclases y polimorfismo. Los conceptos de herencia y polimorfismo forman parte del material que habrá que estudiar, pero **en las grabaciones de este día no se desarrolla su implementación práctica**. `protected` y la relación de los constructores con futuras subclases se mencionan como contenidos posteriores.

---

## 1. Conceptos que debo saber explicar

- Qué es la encapsulación y por qué se cambian los atributos de `public` a `private`.
- Diferencia entre consultar un atributo mediante un getter y modificarlo mediante un setter.
- Cómo se utiliza `this` para distinguir el atributo del objeto del parámetro o variable local.
- Cómo añadir validaciones a un setter y por qué generar métodos automáticamente no añade esas reglas.
- Diferencia entre atributo, constructor y método de instancia.
- Qué significa que dos objetos de la misma clase tengan datos independientes.
- Diferencia entre una referencia `null`, un objeto construido mediante `new` y una referencia que apunta a otro objeto existente.
- Cómo se conserva el estado de velocidad y kilómetros de un coche entre llamadas.
- Qué responsabilidad corresponde al modelo y cuál al código que coordina la ejecución.
- Cómo separar la entrada por Scanner de la lógica del modelo.
- Qué hace el hilo principal y cómo se utiliza `Thread.sleep` para detener temporalmente su ejecución.
- Por qué `sleep` necesita tratar o declarar una posible excepción.
- Cómo dividir un ejercicio en problemas pequeños antes de codificar.
- Cuándo utilizar `for` y cuándo `do-while` en las dos modalidades de carrera.
- Por qué la condición de continuación de la carrera necesita `&&`.
- Cómo seleccionar una referencia a un objeto mediante el operador ternario.
- Diferencia entre un diagrama de flujo y un diagrama de clases.
- Cómo representar atributos de un tipo de clase propio.
- Diferencia entre tener un objeto como atributo y recibirlo como parámetro de un método.
- Cómo utilizar un constructor de una clase para inicializar atributos de otra clase.
- Cómo acceder a los datos de un objeto a través de los getters de otro.

## 2. Sintaxis que debo saber escribir

| Concepto | Sintaxis de referencia |
|---|---|
| Atributo privado | `private double precio;` |
| Constructor sin parámetros | `public Coche() { }` |
| Constructor con parámetro | `public Coche(String marca) { this.marca = marca; }` |
| Getter | `public double getPrecio() { return precio; }` |
| Setter | `public void setPrecio(double precio) { this.precio = precio; }` |
| Método de instancia | `public void acelerar(int velocidad) { ... }` |
| Crear un objeto | `Coche coche = new Coche();` |
| Declarar referencia nula | `Coche coche = null;` |
| Invocar un método | `coche.acelerar(50);` |
| Leer dato por teclado | `int velocidad = scanner.nextInt();` |
| Formar entero aleatorio | `(int) (Math.random() * 41) + 10` |
| Condición doble | `cv < 200 && this.velocidad + velocidad > 250` |
| Operador ternario | `condicion ? valor1 : valor2` |
| Pausa | `Thread.sleep(3000);` |
| Declarar excepción | `public static void main(String[] args) throws InterruptedException` |
| Bucle de condición posterior | `do { ... } while (condicion);` |
| Formato de salida | `System.out.printf("Velocidad: %d%n", coche.getVelocidad());` |
| Atributo de tipo propio | `private Asignatura a1;` |
| Getter de tipo propio | `public Asignatura getA1() { return a1; }` |
| Parámetro de tipo propio | `public void ponerNotas(Alumno alumno) { ... }` |

Los ejemplos con `...` representan cuerpos pendientes, no código Java compilable tal cual.

## 3. Errores frecuentes mencionados en clase y detectados en el código

**Mencionados o corregidos durante la clase:**

- Escribir código directamente sin haber analizado el enunciado ni diseñado las clases.
- Acceder desde `Main` a un atributo que ya es privado.
- Volver a hacer público un atributo en lugar de proporcionar acceso controlado.
- Escribir un getter que no devuelve el dato correspondiente o declarar el retorno incorrectamente.
- Colocar un método fuera de la clase o dentro de otro método.
- Intentar usar Generate con el cursor situado fuera de la clase.
- Meter la lectura por Scanner dentro del modelo en lugar de pasarle los datos por parámetros.
- Confundir la velocidad de incremento con la velocidad actual del coche.
- Permitir una velocidad negativa al frenar o intentar frenar una cantidad negativa.
- Calcular mal el número de enteros del rango aleatorio o aplicar el cast demasiado pronto.
- Repetir manualmente la petición de datos para cada participante en lugar de reutilizar un bucle.
- No declarar `InterruptedException` al utilizar `Thread.sleep` en este ejemplo.
- Usar `||` en lugar de `&&` para terminar la carrera cuando el primer participante alcance la distancia.
- Confundir un atributo `Asignatura` con su identificador numérico.
- Intentar cambiar una nota mediante un getter en vez de un setter.
- Añadir un alumno como atributo de Profesor solo porque el método recibe un alumno.
- Olvidar que el constructor implícito desaparece al declarar otro constructor.

**Observaciones técnicas de contraste:** revisar el anexo C. En particular, el código final no conserva la validación del precio, utiliza el incremento de velocidad en el cálculo de kilómetros y no resuelve empates. No se ha corregido silenciosamente ninguna de esas implementaciones.

## 4. Puntos que la transcripción no conserva correctamente

- **Orden de los audios:** se ha reconstruido mediante el contenido, no a partir de marcas horarias verificadas.
- **Sintaxis de los ejemplos intermedios:** el reconocimiento de voz de `this`, `Math.random`, `Thread.sleep`, nombres de métodos y algunas firmas es irregular. Se ha utilizado el código entregado para recuperar las instrucciones finales.
- **Ternario inicial de ficha técnica:** no puede recuperarse exactamente la expresión que falló antes de utilizar la variable local.
- **Umbrales y cifras:** aparecen números contradictorios durante las pruebas de aceleración y frenado. Se han conservado los ejemplos coherentes con el código final y separado los rangos provisionales.
- **Validación del precio:** la condición exacta respecto a 20.000 no queda totalmente clara; el código final confirma que la validación se eliminó.
- **Diagrama de flujo y diagrama de clases:** las imágenes originales que dibujó el profesor no están disponibles. Los diagramas incluidos son reconstrucciones del contenido verbal, no reproducciones exactas.
- **Notación UML:** se conserva la estructura de tres secciones, los atributos privados, los tipos y las relaciones explicadas. La forma exacta de las flechas y la notación de todas las operaciones no se puede comprobar en el audio.
- **Hilos y excepciones:** la explicación es introductoria. No se conserva una implementación completa de tareas secundarias y no se desarrolla el manejo de excepciones.
- **Ejercicio de asignaturas:** se conserva el enunciado y el análisis de las clases, pero no la corrección completa, que queda anunciada para la siguiente clase. No se especifica cómo generar exactamente las calificaciones decimales o formatear el resultado a dos decimales.

**Cierre de la sesión:** el objetivo principal es pasar de escribir instrucciones aisladas a diseñar objetos con responsabilidades claras, utilizar sus métodos para resolver problemas y comprender las relaciones entre clases antes de implementar el programa.
