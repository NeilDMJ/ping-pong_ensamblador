# Ping-Pong en ensamblador

Pong para dos jugadores escrito en ensamblador x86 de 16 bits para DOS, en modo gráfico VGA de 640×480 y 16 colores.

## Características

- Menú principal, captura de nombres y pantalla de victoria.
- Marcador y temporizador en pantalla.
- Pelota dibujada con el algoritmo de círculo de Bresenham.
- Biblioteca propia de macros para gráficos, texto y teclado (`TASMLIB.inc`).

## Controles

| Acción | Teclas |
|---|---|
| Jugador 1 | `W` / `S` |
| Jugador 2 | Flechas arriba / abajo |
| Comenzar | `Enter` |

## Ejecutar

Con [DOSBox](https://www.dosbox.com), monta la carpeta del proyecto y abre el ejecutable incluido:

```
mount c ruta/del/proyecto
c:
PONG.EXE
```

Para compilarlo con Turbo Assembler:

```
tasm pong.asm
tlink pong.obj
```

## Archivos

```
pong.asm      código del juego
TASMLIB.inc   macros
PONG.EXE      ejecutable para DOS
```
