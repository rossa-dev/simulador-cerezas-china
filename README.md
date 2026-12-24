# Simulador de Retorno Productor — Cerezas Chilenas en China

Aplicación web estática (un solo archivo HTML sin dependencias externas) para estimar el retorno al productor desde el precio mayorista en China (`CNY/caja`) hasta `USD/kg` y `CLP/kg`.

## Funciones
- **Simulador y Cascada:** formato `5 kg` / `2,5 kg`, vía marítima / aérea, tipo de cambio `USD/CNY` y `USD/CLP`, merma, IVA China (`9%` incl.), comisión mayorista, gastos en destino, flete, gastos Chile, comisión exportadora (`% FOB`), packing/materiales y rentabilidad opcional del huerto.
- **Mix de Calibres:** cálculo ponderado por participación y precio (`L/XL`, `J`, `2J`, `3J`, `4J+`) con referencias de mercado `Santina` y `Lapins`.
- **Liquidación y Sensibilidad:** proforma exportable a CSV, matriz de sensibilidad (`vs Flete`, `vs USD/CNY`, `vs Merma %`) e impresión a PDF.
- **Compartir escenarios:** copia resumen listo para WhatsApp/correo o genera un enlace con los parámetros actuales codificados en el fragmento `#s=`.
