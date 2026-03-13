# Simulación Interactiva CMJ
### Víctor Garrido — Ciencias del Deporte · Fuerza y Condicionamiento

## 🚀 [Abrir la simulación](https://vgarrido1995.github.io/cmj-simulation/)

Simulación interactiva del Counter Movement Jump (CMJ) que permite explorar cómo distintos parámetros biomecánicos afectan la altura del salto.

## Características
- **Sliders interactivos:** masa corporal, fuerza máxima, profundidad del contramovimiento, duración propulsiva, RFD
- **7 perfiles predefinidos:** Velocista, Basquetbolista, Futbolista, Voleibolista, Rugby, Recreativo, Élite
- **Animación del salto:** stick figure animado con las fases del CMJ
- **4 gráficos:** Fuerza-Tiempo, Velocidad-Tiempo, Desplazamiento, Potencia
- **Desglose por fases:** Descarga, Frenado excéntrico, Propulsión concéntrica
- **Comparación de escenarios:** guarda hasta 5 configuraciones y compáralas

## Métricas calculadas
- Altura del salto (cm)
- Velocidad de despegue (m/s)
- Impulso neto (N·s)
- Potencia pico (W)
- RSI modificado
- Fuerza relativa (N/kg)

## Fórmulas
```
v = impulso_neto / masa
h = v² / (2 × g)
impulso = ∫F(t)dt − masa × g × t
RSI-mod = h / tiempo_contracción
```

## Uso
Abrir `index.html` en el navegador. No requiere instalación ni servidor.
