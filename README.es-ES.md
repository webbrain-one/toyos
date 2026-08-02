# toyos 
## inicio rápido
```
cd src
make
make qemu-nox
make qemukill
```
si qemu se bloquea, presiona [CTRL + a] [c], qemu entra en modo de comandos, escribe p $pc para imprimir el valor del registro pc actual.
## contenido
```
0 herramientas: cargador de arranque, kernel
1 ensamblador i386
2 configuración inicial
3 gestión de memoria física
4 gestión de memoria virtual
5 hilo del kernel
6 proceso de usuario
7 planificador
8 sincronización
9 sistema de archivos
10 visualización + juego
```

## wiki
- [1.gestión de segmentos y páginas](https://github.com/zzcontinent/toyos/tree/dev/seg_page.md)
- [2.mapa de direcciones](https://github.com/zzcontinent/toyos/tree/dev/address.md)
- [3.pila de funciones](https://github.com/zzcontinent/toyos/tree/dev/stack.md)
- [4.preguntas](https://github.com/zzcontinent/toyos/tree/dev/ask.md)
