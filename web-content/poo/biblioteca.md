# Biblioteca: registro y devolución de préstamos

**Procedencia:** apunte de static y Biblioteca, enunciado y código de corrección facilitado. El guion de estudio es propio; no equivale a una solución literal ni a un examen futuro confirmado.

## Diseño

| Clase | Responsabilidad |
|---|---|
| Main | Crear datos de prueba y solicitar operaciones |
| Biblioteca | Registrar, buscar, validar, finalizar y acumular recaudación |
| Prestamo | Guardar socio, libro, duración y estado; calcular multa |
| Socio | Nombre, DNI y teléfono |
| Libro | Título, autor y código único |

El enunciado registra un Prestamo ya creado; el controlador de la corrección busca socio y libro por identificador y construye el préstamo internamente. Son dos diseños válidos si las responsabilidades y los requisitos se mantienen. En esta ruta se practica el segundo, con días recibidos como parámetros en lugar de constantes.

## Orden de implementación

1. Modelos y constructores; préstamo activo al crearse.
2. Inicializar las listas de Biblioteca.
3. Registrar socios y libros, evitando identificadores duplicados.
4. Buscar objetos y comprobar disponibilidad antes de crear el préstamo.
5. Listar todos y filtrar activos.
6. Finalizar el préstamo activo del socio, calcular la multa una vez, acumularla, mostrar el recibo y mantener el histórico.

## Multas y límites

No confundas días de retorno con días de retraso. Si se usa el modelo de la corrección, retraso = retorno − duración. La interpretación del código facilitado multiplica el precio base, los días de retraso y un factor aleatorio. El enunciado expresa los tramos aleatorios; conviene conservar la distinción entre ambos.

| Retraso | Factor según el enunciado |
|---|---|
| 0 o menos | Sin multa |
| 1–10 | 5–10 |
| Mayor que 10 | 11–20 |

```java
(int)(Math.random() * (maximo - minimo + 1)) + minimo
```

En el código original de corrección, el primer factor era 1–6 y el día 10 entraba en el segundo tramo. Son discrepancias con el enunciado, no reglas que deban memorizarse. Si el cálculo devuelve int, la conversión trunca los decimales. No llames dos veces al cálculo aleatorio al imprimir y acumular.

## Prueba antes de continuar

Un préstamo no aparece en consola si la lista está vacía o si la acción de listado devuelve texto sin imprimirlo. Verifica primero el número de elementos y que se cumplan las condiciones de registro.

[Práctica autónoma](practica.md) · [Apuntes de las sesiones](apuntes-static-biblioteca.md).
