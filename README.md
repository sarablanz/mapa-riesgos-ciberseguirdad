
# 🛡️ Mapa de Riesgos de Ciberseguridad

Este proyecto muestra un **análisis básico de riesgos de ciberseguridad** utilizando una matriz de **Probabilidad × Impacto**, con cálculo de **riesgo inherente** y **riesgo residual** tras la aplicación de controles.

## 📊 Metodología
- **Probabilidad** e **Impacto** en escala de 1 (bajo) a 5 (alto).
- **Riesgo inherente** = Probabilidad × Impacto.
- **Riesgo residual** = Riesgo inherente × (1 − eficacia de controles).
- Clasificación del riesgo: Bajo, Medio, Alto, Crítico.

## 🧰 Tecnologías usadas
- Python  
- Pandas  
- Matplotlib  

## 📌 Funcionalidades
- Tabla de riesgos priorizada por riesgo residual.
- Cálculo automático de niveles de riesgo.
- Visualización en **mapa de riesgos 5×5** (Impacto vs Probabilidad).
