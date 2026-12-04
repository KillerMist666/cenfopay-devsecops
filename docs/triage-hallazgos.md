# Registro de triage de hallazgos · CenfoPay

> Una fila por hallazgo revisado. La **huella** es la columna `huella` de
> `reportes/hallazgos-normalizados.csv` (la genera `tools/security_gate.py`).
> Decisión: **VP** verdadero positivo · **FP** falso positivo · **RA** riesgo aceptado (con excepción y vencimiento).

| # | Huella         |Herramienta| Regla/CVE                          | Ubicación        |Severidad|Decisión| Justificación       | Acción   |Responsable| Fecha   |
|---|----------------|-----------|------------------------------------|------------------|---------|--------|---------------------|----------|-----------|---------|
| 1 |7bd08cefac116ca3|semgrep    |cenfopay-ssti-render-template-string|app/cenfopay/py:44| ALTA    | VP     | Falla Critica       |Bloquear  |           | Semana 4|
| 2 |fa25a1ee3d514fbb|semgrep    | raw-html-format                    |app/cenfopay/py:44| MEDIA   | RA     | Regla sera actuaiada|Actualizar|           | Semana 4|
| 3 |c27a6d8095bcb454|semgrep    | cenfopay-sql-injection             |app/cenfopay/py:60| ALTA    | VP     | Falla Critica       |Bloquear  |           | Semana 4|



## Criterios de decisión usados
- **FP**: la regla dispara pero el flujo de datos no es explotable en este contexto (explica por qué).
- **RA**: es real, pero se acepta temporalmente: existe un control compensatorio y una fecha de vencimiento.
- Todo FP o RA se refleja en el código (`# nosemgrep: <regla>` / `# nosec <id>`) **o** en
  `security/politica-umbrales.yml > excepciones`, nunca solo en este documento.
