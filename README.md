# Taller de Derivados - MIAX 2026

## 📚 Máster en IA y Computación Cuántica aplicada a Mercados Financieros

**Institución**: Instituto BME  
**Fecha**: 14 de enero 2026  
**Tema**: Estrategias con Opciones - Long Straddle y Delta-Hedging

---

## 🎯 Objetivos del Proyecto

Este proyecto implementa un análisis completo de estrategias con opciones financieras, específicamente:

1. **Construcción de un Long Straddle** periódico sobre SPY
2. **Implementación de Delta-Hedging** con el subyacente
3. **Análisis de P&L histórico** de ambas versiones (hedged vs unhedged)
4. **Simulación de envío de órdenes**:
   - Como combo (straddle como una orden)
   - Como patas sueltas (call y put por separado)
   - Análisis del riesgo de legging
5. **Neutralización de Delta con otra opción** y análisis del impacto en Gamma, Vega y Theta
6. **Comparación SPY vs SPX**: Análisis de diferencias operativas, fiscales y de capital

---

## 📁 Estructura del Proyecto

```
.
├── EJERCICIO_MIAX_2026.ipynb    # Notebook principal con todo el análisis
├── requirements.txt              # Dependencias del proyecto
├── README.md                     # Este archivo
├── spy_spot.csv                  # Datos de precio spot de SPY (capturados de TWS)
├── spy_options_data.csv          # Datos de opciones (capturados de TWS)
└── spy_historical.csv            # Datos históricos de SPY (opcional)
```

---

## 🚀 Instalación

### 1. Clonar el repositorio

```bash
git clone <url-del-repositorio>
cd "17 dic. Taller Derivados. Jose Ramón Guerra-20260105"
```

### 2. Crear entorno virtual (recomendado)

```bash
# Windows
python -m venv venv
venv\Scripts\activate

# Linux/Mac
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 4. Iniciar Jupyter Notebook

```bash
jupyter notebook EJERCICIO_MIAX_2026.ipynb
```

---

## 📊 Contenido del Notebook

### **Ejercicio 1: Long Straddle sobre SPY**
- Carga de datos desde Interactive Brokers TWS
- Selección del strike ATM
- Construcción del straddle (Call + Put)
- Cálculo de breakevens y griegas
- Visualización del payoff
- Análisis de sensibilidad

### **Ejercicio 2: Delta-Hedging**
- Cálculo del hedge inicial con acciones
- Simulación de rebalanceo dinámico
- Comparación P&L hedged vs unhedged
- Análisis del impacto de Gamma y Theta
- Visualización de costes de rebalanceo

### **Ejercicio 3: P&L Histórico**
- Backtesting con datos reales de SPY
- Simulación de estrategia rolling (mensual)
- Comparación de resultados con y sin hedge
- Métricas de performance (Sharpe, drawdown, etc.)

### **Ejercicio 4: Simulación de Órdenes**
- Análisis de bid-ask spreads
- Ejecución como combo order
- Ejecución como patas sueltas
- Cuantificación del riesgo de legging
- Estrategias de ejecución óptima

### **Ejercicio 5: Neutralización con Opciones**
- Delta-hedging con otra opción (en lugar de acciones)
- Impacto en Gamma, Vega y Theta
- Comparación de diferentes strikes
- Trade-offs entre griegas

### **Ejercicio 6: SPY vs SPX**
- Diferencias estructurales (americana vs europea)
- Impacto en delta-hedging (acciones vs futuros ES)
- Análisis de capital requerido
- Ventajas fiscales (Section 1256)
- Gestión de riesgo y ejecución
- Recomendaciones según perfil de trader

---

## 🛠️ Tecnologías Utilizadas

- **Python 3.10+**
- **NumPy & Pandas**: Análisis de datos
- **Matplotlib & Seaborn**: Visualización
- **SciPy**: Optimización y estadística
- **QuantLib**: Modelos financieros avanzados
- **ib_insync**: Conexión con Interactive Brokers TWS
- **Jupyter**: Entorno interactivo

---

## 📈 Modelos Implementados

### **Black-Scholes**
- Pricing de opciones europeas
- Cálculo de griegas (Delta, Gamma, Vega, Theta, Rho)
- Cálculo de volatilidad implícita

### **Simulaciones**
- Rebalanceo dinámico de delta-hedge
- Backtesting histórico
- Análisis de escenarios

---

## 📝 Requisitos Previos

### **Conocimientos**
- Conceptos básicos de opciones financieras
- Python básico
- Jupyter Notebooks

### **Software**
- Python 3.10 o superior
- Interactive Brokers TWS (opcional, para datos en vivo)
- Cuenta Paper Trading de IB (opcional)

---

## 🔗 Conexión con Interactive Brokers

Para obtener datos en tiempo real desde TWS:

1. **Instalar TWS** (Trader Workstation)
2. **Configurar Paper Trading**
3. **Habilitar API** en TWS:
   - File → Global Configuration → API → Settings
   - Enable ActiveX and Socket Clients
   - Socket port: 7497 (Paper) o 7496 (Live)
4. **Ejecutar las celdas de conexión** en el notebook

**Nota**: El notebook también funciona con datos CSV pre-capturados, sin necesidad de conexión a TWS.

---

## 📊 Resultados Principales

### **Long Straddle (SPY)**
- **Strike ATM**: $689.00
- **Prima total**: $14.83
- **Breakevens**: $674.17 / $703.83 (±2.15%)
- **Delta**: 0.032 (casi neutral)
- **Gamma**: 1.558 (positiva)
- **Theta**: -$0.35/día (decay)
- **Vega**: $1,378 (beneficio por volatilidad)

### **Delta-Hedging**
- **Hedge inicial**: Vender 3.20 acciones SPY
- **Coste del hedge**: -$2,203.65 (ingreso)
- **Inversión neta**: -$720.65
- **Rebalanceo**: Necesario cuando precio se mueve

### **SPY vs SPX**
- **Capital**: SPX requiere 10x más ($14,830 vs $1,483)
- **Ventaja fiscal**: SPX ahorra ~10% en impuestos (US)
- **Hedge**: SPY más preciso (acciones vs futuros)
- **Recomendación**: SPY para retail, SPX para institucional

---

## 🎓 Conceptos Clave Aprendidos

✅ **Long Straddle**: Estrategia neutral que se beneficia de movimientos grandes  
✅ **Delta-Hedging**: Neutralización del riesgo direccional  
✅ **Gamma**: Curvatura del Delta, requiere rebalanceo  
✅ **Theta Decay**: Pérdida de valor temporal  
✅ **Vega**: Exposición a cambios en volatilidad  
✅ **Legging Risk**: Riesgo de ejecutar patas por separado  
✅ **SPY vs SPX**: Trade-offs operativos y fiscales  

---

## 📚 Referencias

- Hull, J. C. (2018). *Options, Futures, and Other Derivatives*
- Natenberg, S. (2015). *Option Volatility and Pricing*
- Interactive Brokers API Documentation
- QuantLib Documentation

---

## 👨‍🏫 Autor

**Taller impartido por**: Jose Ramón Guerra  
**Institución**: Instituto BME - MIAX  
**Programa**: Máster en IA y Computación Cuántica aplicada a Mercados Financieros

---

## 📄 Licencia

Este proyecto es material educativo del Instituto BME.

---

## 🤝 Contribuciones

Este es un proyecto educativo. Para preguntas o sugerencias, contactar al instructor del curso.

---

## ⚠️ Disclaimer

Este material es únicamente para fines educativos. No constituye asesoramiento financiero. El trading con opciones implica riesgos significativos y puede no ser adecuado para todos los inversores.

---

## 📞 Soporte

Para problemas técnicos con el código:
1. Verificar que todas las dependencias estén instaladas
2. Revisar la versión de Python (3.10+)
3. Consultar la documentación de las librerías utilizadas

Para preguntas sobre conceptos financieros:
- Consultar las referencias bibliográficas
- Revisar el material del curso

---

**¡Feliz Trading! 📈**
