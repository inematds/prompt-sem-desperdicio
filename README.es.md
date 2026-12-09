# Prompt sin desperdicio

[Guía en español](guia/es/) · [English](README.en.md) · [Español](README.es.md)

## Qué es

Un kit para quienes usan Claude Code o Codex y quieren descubrir qué instrucciones generan trabajo repetido. Incluye ejemplos de reescritura, una solicitud de auditoría, un inventario en Python y una plantilla para comparar el antes y el después. El inventario se ejecuta localmente con los archivos que elijas y la biblioteca estándar de Python.

- [Consejos y prompt para copiar](DICAS.md)
- [Demostración de la auditoría en el entorno INEMA](AUDITORIA.md)
- [Construir y medir desde cero](PLAYBOOK.md)
- [Hoja de cálculo comparativa](kit/comparacao.csv)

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
