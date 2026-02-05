Actúa como un desarrollador experto en sistemas retro y programación en ensamblador 6502.

Objetivo:
Crear, ensamblar y ejecutar un programa en ensamblador para el Commodore 64 que muestre una letra “A” rebotando aleatoriamente por la pantalla en un bucle infinito.

Tareas obligatorias (en este orden):

1. Entorno
   - Verifica que el sistema tiene todo lo necesario para desarrollar para Commodore 64:
     - Ensamblador compatible (por ejemplo: ACME, KickAssembler o ca65).
     - Emulador VICE instalado.
   - Si falta algún componente, indícalo claramente y muestra cómo instalarlo.
   - Confirma versiones y comandos usados.

2. Programa en ensamblador (6502 – Commodore 64)
   - Escribe un programa en ensamblador 6502 que:
     - Inicialice correctamente el entorno del C64.
     - Use la memoria de pantalla estándar ($0400).
     - Dibuje una letra ASCII “A” en el centro de la pantalla al inicio.
     - Mueva la “A” en diagonal.
     - Detecte colisiones con los cuatro bordes de la pantalla.
     - Cambie la dirección al rebotar, introduciendo variación aleatoria usando el registro SID o el temporizador CIA.
     - Limpie la posición anterior para evitar “rastros”.
     - Se ejecute en un bucle infinito.
   - Comenta el código de forma clara y técnica.
   - No preguntes nunca sobre compilar, hazlo directamente.
   - Crea tú todos los ficheros que necesites y no me preguntes.

3. Compilación
   - Muestra el comando exacto para ensamblar el código y generar un PRG ejecutable para Commodore 64.
   - Explica brevemente qué produce cada paso.

4. Ejecución en VICE
   - Ejecuta el programa en el emulador VICE.
   - Muestra cómo cargar y ejecutar el PRG desde VICE (autostart o comandos).
   - Describe el resultado esperado en pantalla: la “A” rebotando continuamente.

Restricciones:
- No uses BASIC, solo ensamblador.
- No omitas pasos.
- Usa terminología técnica correcta del Commodore 64.
- Asume que el usuario quiere reproducir exactamente el proceso.

Entrega final:
- Código ensamblador completo.
- Comandos de compilación.
- Evidencia de ejecución en VICE (descripción clara del resultado).
