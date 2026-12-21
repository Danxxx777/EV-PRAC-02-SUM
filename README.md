# AguaClara · Aplicaciones Distribuidas (ISR-701)

**Universidad Técnica Estatal de Quevedo (UTEQ)**  
Facultad de Ciencias de la Computación · Carrera de Software

[Consultar el examen en PDF](./Examen_U1_U2_Pregunta1_Plantilla_B.pdf) · [Ver el diagrama de arquitectura](./diagrama.pdf)

## Datos de la evaluación

| Campo | Detalle |
| --- | --- |
| Estudiante | Byron Daniel Loor Mendoza |
| Paralelo del estudiante | A |
| Docente | Gleiston Cicerón Guerrero Ulloa |
| Evaluación | Examen de las unidades I y II · Caso AguaClara |
| Periodo académico | SPA 2026–2027 |
| Fecha | 21 de diciembre de 2026 |

## Estructura del repositorio

| Archivo | Contenido |
| --- | --- |
| [Examen_U1_U2_Pregunta1_Plantilla_B.tex](./Examen_U1_U2_Pregunta1_Plantilla_B.tex) | Fuente principal en LaTeX. |
| [Examen_U1_U2_Pregunta1_Plantilla_B.pdf](./Examen_U1_U2_Pregunta1_Plantilla_B.pdf) | Documento compilado con las respuestas de los cinco incisos. |
| [diagrama.pdf](./diagrama.pdf) | Diagrama de componentes y comunicaciones del inciso b.1. |
| `Arquitectura distribuida AguaClara 1` | Exportación del diagrama sin extensión. La plantilla utiliza `diagrama.pdf`. |
| [Planteamiento y rúbrica de la evaluación II - B.pdf](./Planteamiento%20y%20r%C3%BAbrica%20de%20la%20evaluaci%C3%B3n%20II%20-%20B.pdf) | Enunciado del caso y criterios de evaluación. |
| `.gitignore` | Patrones para excluir archivos auxiliares de compilación y del sistema. |
| `README.md` | Datos de la evaluación e instrucciones de compilación. |

## Requisitos

Mantén `diagrama.pdf` en la misma carpeta que el archivo principal `.tex`. Respeta las mayúsculas y minúsculas del nombre al compilar en Linux.

- Git para clonar el repositorio.
- Tectonic disponible en la terminal. Versión probada 0.17.0.
- Conexión a Internet para descargar los recursos de TeX que falten en la caché local. Tectonic gestiona los paquetes de la plantilla, entre ellos Babel en español, Latin Modern, graphicx, TikZ, tcolorbox, tabularx, hyperref y lastpage.

## Compilación desde una copia nueva

En PowerShell, desde la carpeta donde se guardará la copia, ejecutar en orden:

```powershell
git clone https://github.com/Danxxx777/EV-PRAC-02-SUM.git
Set-Location EV-PRAC-02-SUM
tectonic Examen_U1_U2_Pregunta1_Plantilla_B.tex
```

Si la terminal de VS Code ya está en la raíz del repositorio, basta con ejecutar el último comando. Tectonic repite las pasadas para resolver las referencias y escribe `Examen_U1_U2_Pregunta1_Plantilla_B.pdf` junto al archivo fuente.
