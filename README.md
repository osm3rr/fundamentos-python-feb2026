# Fundamentos de Python — Proyecto

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Status](https://img.shields.io/badge/Estado-Activo-brightgreen)

✨ Bienvenido al repositorio de ejercicios y apuntes de *Fundamentos de Python*. Este pequeño proyecto reúne los ejemplos y ejercicios usados durante el curso.

**Tabla de contenido**

- **Descripción:** Resumen del proyecto.
- **Requisitos:** Dependencias y versiones.
- **Instalación:** Clonar y ejecutar.
- **Uso:** Cómo ejecutar `fundamentos.py` y ejemplos.
- **Estructura:** Archivos principales.
- **Contribuir:** Cómo colaborar.
- **Licencia y contacto.**

**Descripción**

Repositorio didáctico con ejemplos básicos de Python que acompañan las clases de Fundamentos. Está pensado para estudiantes que empiezan y quieren código limpio, ejecutable y comentado.

**Requisitos**

- **Python:** 3.8 o superior.
- No hay dependencias externas obligatorias para ejecutar los ejemplos básicos.

**Instalación rápida**

1. Clona el repositorio:

```bash
git clone https://github.com/osm3rr/fundamentos-python-feb2026.git
cd fundamentos-python-feb
```

2. Ejecuta el archivo principal de ejemplo:

```bash
python fundamentos.py
```

Si usas un entorno virtual (recomendado):

```bash
python -m venv .venv
.
# Windows
.venv\Scripts\activate
python fundamentos.py
```

**Uso y ejemplos**

El proyecto contiene scripts y notas. Ejecuta `fundamentos.py` para ver ejemplos y/o ejercicios incluidos. A continuación un ejemplo genérico de cómo podría usarse:

```python
# ejemplo de uso básico
from fundamentos import main

if __name__ == '__main__':
    main()
```

Reemplaza `main()` por las funciones presentes en `fundamentos.py` según lo que quieras ejecutar.

**Estructura del proyecto**

- [fundamentos.py](fundamentos.py): Archivo principal con ejercicios y ejemplos.
- [notes.txt](notes.txt): Notas del curso y recordatorios.
- [README.md](README.md): Este archivo.

**Buenas prácticas**

- Usar entornos virtuales para aislar dependencias.
- Añadir comentarios y docstrings a funciones nuevas.
- Mantener ejemplos pequeños y centrados en un solo concepto.

**Contribuir**

Si quieres contribuir:

1. Haz fork del repositorio.
2. Crea una rama con una descripción clara: `feature/mi-ejercicio`.
3. Añade tu código y ejemplos, con pruebas o notas si es relevante.
4. Abre un pull request describiendo los cambios.

Siempre sigue el estilo sencillo y pedagógico del repositorio.

**Licencia**

Este repositorio se distribuye bajo la licencia MIT. Si prefieres otra licencia, abre un issue para discutirlo.

**Contacto**

Para dudas o sugerencias, abre un issue o contacta al autor del repositorio.

---

¡Gracias por usar este repositorio! Si quieres, puedo:

- Añadir un ejemplo ejecutable extra en `fundamentos.py`.
- Generar un `requirements.txt` si vas a añadir dependencias.
- Crear plantillas para ejercicios y pull requests.
