# Nota20

¿Cuánto necesitas sacar en el último parcial para llegar a tu meta? Nota20 calcula el promedio que te falta en una materia con calificaciones de 0 a 20 y evaluaciones por porcentaje.

## Cómo usarla

Abre `index.html` en un navegador moderno o usa la página del proyecto si está publicada en GitHub Pages. La calculadora funciona sin instalar paquetes.

1. Escribe tu meta final. El valor inicial de 10 es editable.
2. Añade las notas que ya tienes y el porcentaje que vale cada actividad. Puedes usar coma o punto y hasta dos decimales.
3. Deja en blanco las notas pendientes. Un cero sí cuenta como calificación.
4. Mueve el control de simulación para ver qué pasaría si sacaras otro promedio en lo que falta.

Pulsa **Ver ejemplo** para explorar un caso sin cambiar tus notas. Con **Salir del ejemplo** vuelves a tus datos.

## Ejemplo

| Actividad | Nota sobre 20 | Peso | Puntos acumulados |
| --- | ---: | ---: | ---: |
| Primer parcial | 14 | 30 % | 4,2 |
| Proyecto | 16 | 30 % | 4,8 |
| Examen final | Pendiente | 40 % | — |

Ya tienes 9 puntos. Para terminar con 14 necesitas **12,5 sobre 20** en el examen final. El cálculo es `(14 − 9) ÷ 0,40 = 12,5`.

El porcentaje pendiente incluye todas las evaluaciones sin nota y cualquier porcentaje sin asignar. Si quedan varias actividades, el resultado es el promedio ponderado que necesitas entre todas. El mínimo se redondea hacia arriba a la centésima. Nota20 no aplica reglas de redondeo, recuperación o asistencia de una institución específica.

## Privacidad

La calculadora hace las operaciones en el navegador. Si el navegador permite el almacenamiento local, guarda la meta, los nombres de las actividades, sus pesos y sus notas en ese dispositivo. En un equipo compartido, usa **Reiniciar** y confirma el borrado al terminar. La aplicación no envía esas entradas a un servidor.

## Desarrollo y pruebas

El HTML, los estilos y el código JavaScript están en un solo archivo. Para probar cambios, abre el archivo en tu navegador y revisa estos casos.

| Meta | Calificaciones y pesos | Resultado esperado |
| ---: | --- | --- |
| 14 | 14 al 30 % y 16 al 30 % | Se necesita 12,5 en el 40 % pendiente |
| 10 | 0 al 50 % | Se necesita 20 en el 50 % pendiente |
| 10 | 20 al 50 % | Meta alcanzada |
| 16 | 8 al 50 % | El máximo posible es 14 |
| 10 | 11 al 50 % y 17 al 50 % | Nota final de 14 |
| 10 | 12 al 60 % y 15 al 45 % | Aviso por superar el 100 % |

Para informar de un error, abre una incidencia con un ejemplo de notas ficticias, el resultado que esperabas y el que mostró la calculadora. Evita publicar datos personales.

## Licencia

Este proyecto se distribuye bajo la [licencia Apache 2.0](LICENSE).
