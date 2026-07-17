# InterpretacionEBCV

Código en Python (Jupyter Notebook) para la interpretación de **ensayos de bombeo a caudal variable** (step-drawdown tests) mediante el ajuste de la ecuación de pozo generalizada de Rorabaugh:

```
s = B·Q + C·Q^n
```

Desarrollado como parte del trabajo *"Desarrollo de un código en Python para la interpretación de ensayos de bombeo a caudal variable y la evaluación hidráulica de pozos"*, presentado en el XIII Congreso Argentino de Hidrogeología y IX Seminario Hispano-Latinoamericano sobre Temas Actuales de la Hidrología Subterránea (2026).

## Qué hace

- Ajusta simultáneamente dos modelos por mínimos cuadrados no lineales (`scipy.optimize.curve_fit`):
  - **Modelo I** (n libre, Rorabaugh 1953)
  - **Modelo II** (n = 2, Jacob 1947)
- Evalúa la coherencia hidrogeológica de los parámetros ajustados (B, C > 0; n < 8) y reporta MAE, RMSE, R² e intervalos de confianza al 95 %.
- Genera automáticamente: gráfico de descenso vs. tiempo, gráfico de ajuste del modelo, curva teórica de pozo (descenso y nivel dinámico) y curvas características (pérdidas de acuífero, pérdidas de pozo, caudal específico, eficiencia hidráulica).
- Exporta todas las figuras en PNG a 300 dpi, calidad de publicación.
- Admite dos modos de entrada: registro temporal completo (Excel) o solo los pares (Q, s) estabilizados por escalón, útil para reinterpretar ensayos ya procesados.

## Instalación

```bash
pip install -r requirements.txt
jupyter notebook InterpretacionEBCV.ipynb
```

Requiere Python ≥ 3.10.

## Uso

1. Abrir `InterpretacionEBCV.ipynb`.
2. Completar el bloque **Identificación del Ensayo** (BLOQUE 0) con nombre del pozo, ubicación, fecha, caudales y descensos estabilizados por escalón, y nivel estático.
3. (Opcional) Si se dispone del registro temporal completo del ensayo, cargar un archivo `datos_ensayo_bombeo_escalonado.xlsx` con las columnas `tiempo_manual_m`, `descenso_manual_m`, `escalon_manual`, `caudal_m3h` (y opcionalmente las columnas `_diver` si se usó sensor Diver) — ver BLOQUE 1.
4. Ejecutar los bloques en orden. El BLOQUE 3 muestra la tabla comparativa de ambos modelos; elegir el modelo definitivo en el BLOQUE 4 según criterio hidrogeológico.
5. Los bloques siguientes generan las figuras y la tabla de resultados finales.

Carpeta `ejemplos/` incluye las figuras de salida para uno de los pozos analizados en el trabajo (Finca Los Cardones).

## Limitaciones

- Con el diseño estándar de tres escalones, el Modelo I (n libre) tiene cero grados de libertad: el ajuste es una interpolación exacta y las métricas estadísticas no son estimables. Bierschenk (1963) recomienda un mínimo de cuatro escalones para estimaciones más robustas.
- Validado sobre seis ensayos en pozos de Cafayate, Salta, comparando contra el software GWW. Se recomienda ampliar la validación a más casos y contextos hidrogeológicos.

## Referencias

- Bierschenk, W.H. (1963). *Determining well efficiency by multiple step-drawdown tests.* International Association of Scientific Hydrology, Publication 64, 493–507.
- Jacob, C.E. (1947). *Drawdown test to determine effective radius of artesian well.* Transactions of the ASCE, 112, 1047–1070.
- Lennox, D.H. (1966). *Analysis and application of step-drawdown test.* Journal of the Hydraulics Division, ASCE, 92(6), 25–47.
- Rorabaugh, M.I. (1953). *Graphical and theoretical analysis of step-drawdown test of artesian well.* Proceedings ASCE, 79, Separate No. 362, 1–23.

## Autor

Geól. Gabriel Eduardo Farfán — Universidad Nacional de Salta, Cátedra de Hidrogeología / Geología de los Recursos Hídricos.

## Licencia

MIT — ver [LICENSE](LICENSE).
