# Material adicional del Lab 3c

Material complementario a la entrega: no hace falta para ejecutar el simulador, pero permite revisar cómo se
verificó LOVELACE y comparar el benchmark con el original. Todos los comandos se ejecutan desde la carpeta
`lab3c/`.

| Carpeta / archivo | Qué es |
|---|---|
| [`verificacion.md`](verificacion.md) | Resumen de la verificación contra la LC-3: benchmark completo, modo interactivo, prueba diferencial de las 17 subrutinas reescritas y pruebas exhaustivas |
| [`pruebas/test_isa.py`](pruebas/test_isa.py) | Las 81 pruebas automáticas de las instrucciones de la ISA, que usan el simulador y el ensamblador de `simulador/` |
| [`benchmark_sin_optimizar/`](benchmark_sin_optimizar/) | El benchmark portado a LOVELACE **sin optimizar**: el código de cada grupo con solo los cambios de aritmética de punteros, para compararlo módulo por módulo con la versión optimizada de `benchmark/` |
| [`perfil_lc3.md`](perfil_lc3.md) | Perfil del benchmark en la LC-3 original: instrucciones por módulo, por opcode y por patrón de código. Es el dato con el que se eligió cada instrucción nueva |

## Pruebas de las instrucciones

```
python adicionales/pruebas/test_isa.py
```

Resultado esperado: `Ran 81 tests … OK`.

## Benchmark sin optimizar

Ya ensamblado:

```
python simulador/simulador.py adicionales/benchmark_sin_optimizar/benchmark_portado.hex
```

Da `Instrucciones ejecutadas: 371296 (programa 357576, SO 13720)` y 15 800 bytes, con la misma salida de la
calculadora que la LC-3. Para volver a ensamblarlo (genera exactamente la misma imagen):

```
python simulador/ensamblador.py adicionales/benchmark_sin_optimizar/main_benchmark.asm -L adicionales/benchmark_sin_optimizar/lib -o adicionales/benchmark_sin_optimizar/benchmark_portado
```

Los cambios del porte están marcados en los módulos con el comentario `[G23]`.

El resto de las pruebas (la diferencial y las exhaustivas, que comparan contra un simulador de la LC-3) y las
herramientas del porte, del modelo de ciclos y del estudio de aporte están en el repositorio completo del grupo.
