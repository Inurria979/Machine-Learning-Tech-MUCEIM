# Second Practical Laboratory — The Privacy Filter

> ⏳ **Pendiente.** Esta práctica todavía no está realizada; solo está preparada la estructura de carpetas.

## El enunciado (resumen propio)

La práctica plantea si **un modelo de lenguaje pequeño puede aprender a proteger datos personales**. Se construye un filtro que se ejecuta en local, detecta los datos personales de un documento y los sustituye por marcadores (por ejemplo, `[GIVENNAME_1]`) antes de enviarlo a un modelo en la nube.

- **Parte A, recorrido guiado**: ejecutar el notebook de la plantilla, que evalúa varios filtros sin ajuste fino (expresiones regulares, Qwen3-0.6B zero-shot y few-shot, y Qwen3-4B), ajusta **Qwen3-0.6B con LoRA** sobre textos sintéticos de OpenPII Masking Mini 10K y compara los resultados.
- **Parte B, banco de pruebas propio** (parte principal): crear documentos de oficina realistas y medir el filtro sobre ellos, con y sin ajuste fino.
  - Al menos 30 documentos de cuatro tipos, tres formatos (`.docx` y `.xlsx` obligatorios) y dos idiomas.
  - Al menos 250 datos personales anotados, algunos documentos sin ninguno y casos difíciles a propósito.
  - Reglas de etiquetado escritas antes de generar los documentos y clave de respuestas revisada a mano.
  - Solo datos ficticios, y nunca se entrena con el banco de pruebas.
- **Evaluación del filtro**: al menos cuatro filtros sobre el mismo banco. La medida principal es la **tasa de fuga** (datos que no quedan totalmente enmascarados), con su intervalo del 95 % y desglosada por tipo de documento, idioma y etiqueta. También se analizan los fallos y se comparan los resultados con los del recorrido guiado.
- **Entregables**: informe PDF, notebook de Google Colab ejecutado de principio a fin y un `.zip` con el banco de pruebas y copias enmascaradas de al menos tres documentos.
- **Evaluación**: análisis y conclusiones 30 %, calidad del banco de pruebas 25 %, rigor de la evaluación 25 %, código y reproducibilidad 10 %, claridad 10 %.

## Resultado

Pendiente.

## Estructura prevista

| Ruta | Contenido previsto |
|---|---|
| `my_bench/` | Documentos del banco de pruebas, junto con `answer_key.csv` (`file, label, value`) y `documents.csv` (`file, type, language`). Es el nombre de carpeta que espera el notebook. |
| `masked/` | Copias enmascaradas de al menos tres documentos. |
| `report/` | Informe final en PDF y su fuente. |
| `report/figures/` | Figuras del informe. |

El notebook ejecutado se guardará en la raíz de esta carpeta.
