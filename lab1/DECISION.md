# Lab 1 · Decisión

## 1. Tabla de resultados

| Configuración | Aciertos | Inválidas | Tokens | Segundos | Costo estimado (USD) |
|---|---|---|---|---|---|
| cascada-armada | 20/20 | 0 | 18576 | 122.9 | 0.0 |
| nube-chico | 20/20 | 0 | 15587 | 62.0 | 0.0 |
| nube-grande | 20/20 | 0 | 6163 | 109.4 | 0.0 |

## 2. Gráfico

![Aciertos contra gasto](resultados/grafico.svg)

Las tres configuraciones obtuvieron 20/20 aciertos y 0 respuestas inválidas.

- Menos tokens: `nube-grande`, 6163.
- Menos tiempo: `nube-chico`, 62.0 s.
- La cascada utilizó 18576 tokens y tardó 122.9 s.
- Los costos son 0.0 USD porque los modelos fueron gratuitos; no representan tarifas reales.

## 3. Casos importantes

- **R17:** las tres configuraciones dieron confianza baja y acertaron. La cascada escaló a `nube-grande`; tampoco obtuvo confianza alta.
- **R07:** `nube-chico` acertó con confianza alta, 931 tokens de salida y 3.61 s. `nube-grande` usó 179 tokens y tardó 3.77 s. La cascada no escaló.
- **R20:** `nube-chico` y `nube-grande` dieron confianza baja y acertaron.
- **R16:** `nube-chico` dio confianza baja y 2204 tokens de salida en 9.10 s. La cascada escaló a `nube-grande`, que acertó con confianza alta y 261 tokens de salida.

## 4. Regla de ruteo de modelos

| Tarea | Configuración recomendada | Razón |
|---|---|---|
| Reclamos de rutina | `nube-grande` directo | 20/20 aciertos y solo 6163 tokens totales. |
| Reembolsos pendientes | `nube-grande` directo | Respuestas cortas; R07 usó 179 tokens frente a 931 de `nube-chico`. Escalar si hay monto alto o confianza baja. |
| Sospecha de fraude | `nube-grande` + revisión humana | R17 obtuvo confianza baja en las tres configuraciones. |
| Cascada armada | Escalar solo con confianza baja o validación insuficiente | Escaló 8 de 20 casos y tardó 122.9 s, más que las ejecuciones directas. |

## 5. Lo que el chequeo no verifica