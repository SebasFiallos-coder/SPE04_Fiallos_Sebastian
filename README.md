# SPE04: Memoria compartida POSIX

Estudiante: Sebastian Fiallos
Materia: Sistemas Operativos, ITID452

El emisor crea la memoria compartida y envía un mensaje. El receptor lo invierte y devuelve la respuesta.

## Compilación
    gcc -Wall -Wextra emisor.c -o emisor -lrt
    gcc -Wall -Wextra receptor.c -o receptor -lrt

## Ejecución
Ejecutar ./emisor en una terminal, escribir el mensaje y luego ejecutar ./receptor en otra.
EOF

