# Semgrep JSON Report Organizer

Herramienta en Python para procesar un reporte JSON generado por Semgrep y convertirlo en un reporte de texto más simple y legible.

## Objetivo del proyecto

Este proyecto busca automatizar la lectura de resultados SAST en formato JSON y generar un resumen ordenado de hallazgos de seguridad.

## Contexto profesional

En proyectos de seguridad ofensiva, SSDLC o revisión de código seguro, herramientas como Semgrep pueden generar reportes extensos en formato JSON. Este script permite transformar esos resultados en un archivo más fácil de revisar, documentar o compartir como evidencia técnica.

## Estructura del proyecto

```text
semgrep-json-report-organizer/
├── examples/
│   └── resultados_sast.json
├── reports/
│   └── vulnerabilidades_criticas.txt
├── src/
│   └── parser_semgrep.py
├── tests/
├── docs/
├── .gitignore
└── README.md
```

Entrada

El script lee el archivo:

examples/resultados_sast.json
Salida

El script genera el reporte:

reports/vulnerabilidades_criticas.txt

Ejecución


Desde la raíz del proyecto, ejecutar:

python src/parser_semgrep.py
Resultado esperado

El programa genera un archivo .txt con información resumida de los hallazgos:

CWE asociado
Archivo afectado
Línea del hallazgo
Descripción del problema


Tecnologías utilizadas
Python 3
JSON
Semgrep
Git / GitHub



## Uso colaborativo

Este proyecto puede ser usado como base para practicar control de versiones con Git y GitHub, trabajando con ramas, commits y Pull Requests.