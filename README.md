# SPE04 - Comunicación entre Procesos con Memoria Compartida POSIX

* **Asignatura:** Sistemas Operativos
* **Estudiante:** Sebastian Fiallos
* **Fecha:** 21/12/2026

## Descripción
Práctica desarrollada en lenguaje C que implementa la comunicación entre dos procesos independientes mediante memoria compartida POSIX. La sincronización y coordinación entre ambos procesos se gestiona utilizando una bandera de estado definida en `comun.h` junto con pausas controladas.

## Estructura del proyecto
* **`comun.h`:** Define el nombre del segmento de memoria compartida, el tamaño máximo del búfer y la estructura de datos que ambos procesos comparten.
* **`emisor.c`:** Crea el segmento de memoria, solicita un mensaje por teclado al usuario, espera a que el proceso receptor lo procese (`estado == 2`), imprime el resultado y finalmente elimina el segmento mediante `shm_unlink()`.
* **`receptor.c`:** Se conecta al segmento de memoria existente, espera a que haya un mensaje disponible y ejecuta el procesamiento de la cadena de texto.

## Modificación realizada
En el bloque de procesamiento de `receptor.c` se sustituyó la conversión a mayúsculas por una rutina que invierte el texto recibido (de atrás hacia adelante) directamente sobre la memoria compartida:

* **Entrada:** `"hola sistemas operativos"`
* **Salida:** `"sovitarepo sametsis aloh"`

## Compilación
Ejecuta los siguientes comandos en la terminal para compilar ambos programas enlazando la biblioteca de tiempo real (`-lrt`):

```bash
gcc -Wall -Wextra emisor.c -o emisor -lrt
gcc -Wall -Wextra receptor.c -o receptor -lrt
```

## Ejecución
Abre dos terminales distintas y ejecuta los programas en el siguiente orden:

1. **Terminal 1 (Emisor):** Crea la memoria compartida y espera el ingreso de texto.
   ```bash
   ./emisor
   ```
2. **Terminal 2 (Receptor):** Lee el mensaje ingresado, lo invierte y actualiza el estado.
   ```bash
   ./receptor
   ```
