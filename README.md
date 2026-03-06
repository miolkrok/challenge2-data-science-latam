# Telecom X - Análisis de Churn de Clientes

## Descripción

Este proyecto contiene el análisis de churn (evasión) de clientes de Telecom X para identificar los factores que influyen en la decisión de abandonar la empresa. El análisis incluye:

- Limpieza y transformación de datos desde JSON anidado
- Análisis descriptivo de variables numéricas y categóricas
- Distribución de churn y patrones por perfil de cliente
- Análisis de correlación entre variables
- Recomendaciones estratégicas para retención

## Archivos

- `TelecomX_LATAM.ipynb`: Cuaderno con análisis completo paso a paso
- `TelecomX_Informe_Final.ipynb`: Informe consolidado con conclusiones y recomendaciones
- `telecomx_churn_clean.csv`: Dataset limpio y tratado
- `TelecomX_Data.json`: Datos originales de la API

## ¿Cómo usar en Google Colab?

### Importar desde GitHub

1. Abrir Google Colab
2. Click en **File > Open notebook**
3. Seleccionar la pestaña **GitHub**
4. Copiar y pegar el link del repositorio
5. Seleccionar el archivo `.ipynb` deseado

## Requisitos

El cuaderno utiliza las siguientes librerías:
- pandas
- matplotlib
- seaborn

Google Colab ya incluye estas librerías preinstaladas.

## Resultados

El análisis concluye que los principales factores de riesgo son:

- **Tenure bajo**: Clientes nuevos (<12 meses) tienen mayor probabilidad de churn
- **Contrato mensual**: ~42% tasa de churn vs ~3% en contratos bi-anuales
- **Electronic check**: Método de pago con mayor churn (~45%)
- **Fiber optic**: Servicio de internet con mayor riesgo que DSL

**Tasa de churn total**: 26.5% (1,869 de 7,043 clientes)
