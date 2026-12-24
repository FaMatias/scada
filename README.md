# SCADA HMI — Simulador de planta potabilizadora

Un panel SCADA/HMI web que simula una planta potabilizadora completa (ETAP) con su línea de tratamiento de lodos. Vengo de años operando planta y SCADA de verdad, y quise recrear esa experiencia en el navegador: pantallas por etapa, instrumentos con sus tags, alarmas y valores moviéndose en vivo.

**Demo:** https://famatias.github.io/scada/

## Qué simula

El recorrido completo del agua, en nueve etapas:

1. Agua cruda (captación): turbidez, pH, caudal, conductividad, UV-254, nivel, SDI.
2. Coagulación: dosificación de coagulante, silo, mezcla rápida, eficiencia de remoción.
3. Floculación: polielectrolito, paletas, gradiente, calidad del flóculo.
4. Decantación: turbidez de salida, carga superficial, puente barredor, purga de lodos.
5. Filtración: filtros rápidos de arena, ΔP, turbidez filtrada, contralavado.
6. Desinfección: cloro residual, CT, THM, hipoclorito.
7. Regulación de pH de salida.
8. Agua tratada y salida a red: caudal, presión, depósitos.
9. Tratamiento de lodos: espesador, acondicionamiento con polímero, deshidratación y almacenamiento de torta.

Además tiene KPI de planta, resumen de dosificación química, estado de bombas/equipos y registro de eventos.

## Aclaración importante

Todos los valores son **simulados**: no hay ninguna planta real conectada. Es una herramienta de demostración y entrenamiento, inspirada en mi experiencia operando, no un sistema de control.

## Tecnologías

HTML, CSS y JavaScript sin frameworks (`index.html`, `styles.css`, `app.js`), con gráficos en canvas. Sin backend ni registro: abrís la demo y la simulación arranca sola.

## Estado

Versión 5.0, publicada y funcionando. Lo voy puliendo cuando se me ocurre alguna mejora de proceso o de pantalla.
