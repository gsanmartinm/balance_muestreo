# Observabilidad de Muestreo

Herramienta web para saber, antes de muestrear, si un plan de muestreo permite cerrar el balance de un circuito de procesamiento de minerales y calcular sus recuperaciones.

**Abrir:** https://gsanmartinm.github.io/balance_muestreo/

## Uso

1. **Circuito:** define los nodos y cómo se conectan las corrientes. Indica qué nodos son distribuidores (salidas con la misma ley).
2. **Muestreo:** marca dónde se miden leyes o flujo de sólidos, qué corrientes no tienen acceso y qué elementos se analizan.
3. **Análisis:** revisa los grados de libertad, qué flujos, leyes y recuperaciones son calculables, y qué puntos mínimos faltan.

Los circuitos se procesan y guardan solo en el navegador. Para conservarlos o compartirlos, usa «Guardar o cargar un circuito».

## Método

Se plantean los balances de sólidos y de cada elemento por nodo, la igualdad de leyes en los distribuidores y las mediciones. La observabilidad se obtiene del rango y el espacio nulo del Jacobiano en un punto factible al azar, con aritmética modular exacta.

El resultado es estructural: indica si el balance tiene solución única, no con qué precisión. Supone régimen estacionario y no incluye agua ni granulometría.

## Desarrollo

Es un solo archivo, `index.html`, sin compilación ni dependencias.
