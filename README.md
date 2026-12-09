# Minutar (V3) — Configuración y Diccionarios de Minutado

Conjunto de diccionarios y plantillas base de la versión 3 del sistema de minutado audiovisual.

> **Categoría:** Análisis Audiovisual · Configuración  
> **Stack principal:** Taxonomías de Minutado (V3)  
> **Autor:** Daniel San Miguel López  
> **Portfolio:** https://danielsanmiguel.vercel.app

---

## 1. Funcionalidades principales

1. **Catálogos listos para sesiones de minutado:**
   - Definición estructurada de `elementos`, `escenas`, `pantalla`, `personajes`, `secuencias`, `tramas` y `zonas`.

---

## 2. Arquitectura del repositorio

```text
Minutar/
├── .gitignore
├── MinutarV3/elementos.txt
├── MinutarV3/escenas.txt
├── MinutarV3/pantalla.txt
├── MinutarV3/personajes.txt
├── MinutarV3/secuencias.txt
├── MinutarV3/tramas.txt
└── MinutarV3/zonas.txt
```

---

## 3. Puesta en marcha

```bash
# Clonar el repositorio
git clone https://github.com/Dvni9/Minutar.git
cd Minutar

# Ejecutar
# Copiar la carpeta MinutarV3/ junto al ejecutable de la suite Minutar
```

---

## 4. Tecnologías utilizadas

| Capa | Tecnología | Uso |
|---|---|---|
| Configuración | Archivos de taxonomía (.txt) | Categorías de etiquetado temporal |
