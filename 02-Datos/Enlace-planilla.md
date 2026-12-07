# Planilla de asistencia

- **Enlace a Google Sheets (cualquier persona con el enlace puede ver):** [https://docs.google.com/spreadsheets/d/18uEKO62VEDYyTFmLjtY5XD5hwpJ8svlHwJ5ZC-2bpog/edit?usp=drivesdk]
- **Archivo subido:** `02-datos/planilla.xlsx`

## Hojas incluidas

1. Datos
2. Clasificación
3. Resumen del curso
4. Plan de contactos

## Fórmulas principales utilizadas

- **Ausencias totales:** `=B5+C5` (suma de ausencias justificadas e injustificadas; las llegadas tarde no se cuentan como ausencias).
- **Porcentaje de asistencia:** `=(20-F5)/20` (calculado sobre 20 días hábiles).
- **Clasificación por categoría:** `=SI(G5>=0,9;"Sin alerta";SI(G5>=0,8;"Seguimiento";"Intervención"))`
- **Alerta de puntualidad:** `=SI(D5>=5;"Sí";"No")` (5 o más llegadas tarde en el período).
- **Indicadores y recuentos:** `=PROMEDIO(...)`, `=SUMA(...)`, `=CONTAR.SI(...)` y `=CONTAR.SI.CONJUNTO(...)`.

## Gráfico

**Qué muestra:** La distribución de los 28 estudiantes de 2.º año B según su categoría de asistencia en 20 días hábiles (**16 Sin alerta**, **7 Seguimiento** y **5 Intervención**), con **86,6 %** de asistencia promedio, **4** alertas de puntualidad (`E13`, `E20`, `E25`, `E27`) y **3** casos en *Intervención* sin contacto familiar previo (`E25`, `E27`, `E28`).
