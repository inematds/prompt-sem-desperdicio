# Prompt sin desperdicio

[Guía en español](guia/es/) · [English](README.en.md) · [Español](README.es.md)

## Qué es

Un kit para quienes usan Claude Code o Codex y quieren descubrir qué instrucciones generan trabajo repetido. Incluye ejemplos de reescritura, una solicitud de auditoría, un inventario en Python y una plantilla para comparar el antes y el después. El inventario se ejecuta localmente con los archivos que elijas y la biblioteca estándar de Python.

- [Consejos y prompt para copiar](DICAS.md)
- [Demostración de la auditoría en el entorno INEMA](AUDITORIA.md)
- [Construir y medir desde cero](PLAYBOOK.md)
- [Hoja de cálculo comparativa](kit/comparacao.csv)

## Cuánto cuesta

La guía y el kit son gratuitos. Para la auditoría y las pruebas, necesitas tener acceso a Claude Code o a Codex, y el uso gasta el límite de tu plan. El inventario en Python se ejecuta en tu computadora sin gastar IA. Consulta el precio del plan en el sitio oficial.

- **🧠 IA:** Lee tus reglas, entrega el diagnóstico y ejecuta la tarea de prueba en las dos versiones. Todo esto gasta el límite de tu plan.
- **⚙️ Programa, sin IA:** El inventario en Python lee los archivos que eliges y señala líneas sospechosas. Se ejecuta en tu computadora, sin internet y sin clave.

## Qué incluye el kit

Este kit te ayuda a encontrar las reglas que hacen que Claude Code o Codex repitan trabajo y a probar una versión mejor antes de cambiar nada. Para eso, recibes lo siguiente:

**Las piezas principales**

- **[Inventario de instrucciones](kit/auditar.py)**: lee los archivos que eliges y muestra el tamaño y las líneas con señales de exceso, para que los evalúes.
- **[Solicitud de auditoría para copiar (en portugués)](DICAS.md)**: le pide al agente un informe con evidencias, riesgos y pruebas, sin aplicar ningún cambio.
- **[Tabla de ocho antipatrones (en portugués)](DICAS.md)**: muestra ocho hábitos que pueden generar desperdicio, qué probar en su lugar y qué conservar.
- **[Hoja de cálculo de comparación](kit/comparacao.csv)**: trae las columnas listas para que anotes aprobación, tiempo, llamadas, tokens (texto procesado) y costo.

**Qué más incluye**

- **[Manual del primer diagnóstico (en portugués)](PLAYBOOK.md)**: enseña a preparar las copias, comparar la regla original con la nueva y decidir cuál se queda.
- **[Ejemplo de reescritura (en portugués)](DICAS.md)**: compara una regla exagerada con una versión más clara, que mantiene la aprobación para acciones de riesgo.
- **[Archivo de práctica](exemplos/CLAUDE.md)**: trae reglas exageradas y una versión candidata, para que pruebes el inventario antes de usar tus archivos.
- **[Auditoría demostrada (en portugués)](AUDITORIA.md)**: muestra qué encontró una lectura real de cinco archivos y qué falta medir todavía.

## Instalación técnica

Python 3.9 o posterior. Ejecuta estos comandos en la carpeta de este repositorio.

```bash
python3 kit/auditar.py exemplos/CLAUDE.md
python3 kit/auditar.py ~/.claude/CLAUDE.md /caminho/do/projeto/CLAUDE.md
```

Selecciona solo los archivos que quieras analizar. El programa devuelve tamaños, hashes y números de línea donde detecta posibles indicios. La revisión humana determina si hay excesos. La CLI escribe en `stdout` y puedes ejecutarla sin proporcionar una clave. El informe puede revelar las rutas de los archivos. Resume los resultados antes de compartirlos.

## El proceso, de principio a fin

1. 🧠 Elige una tarea representativa y anota qué debe entregar.
2. ⚙️ Ejecuta `python3 kit/auditar.py arquivo.md` y examina solo las líneas relevantes.
3. 🧠 En una versión actualizada de Claude Code, usa `/doctor prompt-audit` en la sesión del proyecto. Pide solo el diagnóstico y rechaza las ediciones. En un agente propio creado con Claude Platform, `/claude-api prompt-audit` examina los prompts y las descripciones de las herramientas, y `/claude-api harness-audit` examina la implementación que rodea al modelo.
   En el entorno auditado, la primera ejecución agotó el plazo y la segunda devolvió un informe. Puedes continuar con el inventario local y la solicitud de DICAS.md.
4. 🧠 Elige una hipótesis, reescribe una regla en una copia y usa la misma entrada en ambas versiones.
5. ⚙️ Registra todos los intentos en `kit/comparacao.csv`. Compara los aciertos, el tiempo, las llamadas y el consumo por resultado aprobado. Usa las mediciones disponibles en tu plan o en tu entorno.
