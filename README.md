# 📊 Análisis de Aprobación de Préstamos Bancarios — Dashboard Power BI

<div align="center">

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Completado-brightgreen?style=for-the-badge)

</div>

---

## 📋 Descripción del Proyecto

Dashboard interactivo desarrollado en **Power BI** que analiza **45,000 solicitudes de préstamos bancarios** para identificar patrones de aprobación, evaluar factores de riesgo crediticio y comprender el comportamiento de los solicitantes.

Este tablero permite a las instituciones financieras tomar **decisiones basadas en datos** al visualizar indicadores clave de rendimiento y factores de riesgo de manera clara e intuitiva.

---

## 🎯 Objetivos

- Analizar los patrones de aprobación y rechazo de préstamos
- Comprender el impacto del puntaje crediticio, ingreso y nivel educativo en las decisiones de préstamo
- Identificar segmentos de solicitantes de alto y bajo riesgo
- Proporcionar un resumen ejecutivo para la toma de decisiones

---

## 📈 Indicadores Clave (KPIs)

| Indicador | Valor |
|---|---|
| 📝 **Total de Solicitudes** | 45,000 |
| ✅ **Préstamos Aprobados** | 10,000 |
| ❌ **Préstamos Rechazados** | 35,000 |
| 📊 **Tasa de Aprobación** | 22.2% |
| 💰 **Monto Total de Préstamos** | $431,242,090 |

---

## 🗂️ Descripción del Conjunto de Datos

El conjunto de datos contiene **45,000 registros** con información demográfica, financiera y crediticia de los solicitantes:

| Campo | Descripción | Valores posibles |
|---|---|---|
| Edad | Edad del solicitante | 21 – 144 años |
| Género | Género del solicitante | Masculino, Femenino |
| Educación | Nivel educativo | Secundaria, Técnico, Licenciatura, Maestría, Doctorado |
| Ingreso | Ingreso anual del solicitante | Variable numérica |
| Experiencia laboral | Años de experiencia laboral | 0 – 125 años |
| Propiedad de vivienda | Tipo de vivienda | Alquiler, Propia, Hipoteca, Otro |
| Monto del préstamo | Monto del préstamo solicitado | Variable numérica |
| Propósito del préstamo | Finalidad del préstamo | Personal, Educación, Médico, Emprendimiento, Mejora del Hogar, Consolidación de Deuda |
| Tasa de interés | Tasa de interés del préstamo | Variable numérica (%) |
| Porcentaje préstamo/ingreso | Relación préstamo respecto al ingreso | 0 – 1 |
| Historial crediticio | Antigüedad del historial crediticio | 2 – 4 años |
| Puntaje crediticio | Puntaje de crédito del solicitante | 350 – 850 |
| Historial de impagos | Impagos previos registrados | Sí, No |
| Estado del préstamo | Resultado de la solicitud | 1 = Aprobado, 0 = Rechazado |

---

## 📊 Características del Dashboard

El tablero incluye los siguientes visuales interactivos:

- 🏠 **Préstamos aprobados por propiedad de vivienda** — Gráfico de barras horizontales
- 🍩 **Total de solicitudes por estado del préstamo** — Gráfico de dona
- 📊 **Puntuación de crédito vs aprobación de préstamo** — Gráfico de barras apiladas
- 💵 **Ingreso vs monto del préstamo** — Gráfico de dispersión
- 🎯 **Monto total de préstamos por propósito** — Gráfico de columnas
- 🔍 **Filtros de clientes y préstamos** — Segmentadores interactivos por género y perfil
- 📌 **Tarjetas de indicadores** — Tasa de aprobación, montos totales, solicitudes aprobadas y rechazadas

---

## 💡 Hallazgos Clave

1. **La tasa de aprobación general es del 22.2%**, lo que indica un proceso de evaluación crediticia riguroso
2. **Los solicitantes con puntajes crediticios más altos** tienen tasas de aprobación significativamente mayores
3. **El propósito del préstamo influye en el monto solicitado**: educación y emprendimiento presentan los montos más altos
4. **El tipo de vivienda impacta en la aprobación**: los solicitantes que alquilan representan el mayor volumen de solicitudes
5. **El ingreso por sí solo no garantiza la aprobación**; el historial crediticio y los impagos previos son factores determinantes

---

## 🛠️ Herramientas y Tecnologías Utilizadas

| Herramienta | Uso |
|---|---|
| **Power BI Desktop** | Creación del dashboard y visualizaciones interactivas |
| **DAX** | Medidas calculadas y columnas calculadas para traducción de datos |
| **Power Query** | Transformación y limpieza de datos |
| **CSV** | Fuente de datos original |

---

## 📁 Estructura del Proyecto

```
📦 Análisis-Aprobación-Préstamos-Bancarios
 ├── 📊 Dataset.pbix       → Archivo de Power BI con el dashboard completo
 ├── 📄 Dataset.csv         → Conjunto de datos original (45,000 registros)
 ├── 📸 Dashboard.pdf         → Captura de pantalla del dashboard final
 └── 📝 README.md             → Documentación del proyecto (este archivo)
```

---

<div align="center">

⭐ *Si este proyecto te resultó útil, ¡dale una estrella al repositorio!* ⭐

</div>
