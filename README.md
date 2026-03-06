# 🗑️ Residuos Urbanizaciones — Base de Datos Normalizada

Proyecto Integrador — Diseño e implementación de un modelo relacional normalizado hasta 3FN para gestionar y analizar la recolección de residuos en urbanizaciones.

**Grupo** | Bases de Datos · MySQL · SQL

---

## 👥 Integrantes

| N° | Nombre |
|----|--------|
| 1 | GILER RISCO MILENA TAHILY |
| 2 | LONDO DUCHI STALYN ALFREDO |
| 3 | MACIAS URGILES ANGELICA MARIA |
| 4 | MENOSCAL CHIRIGUAYA DANIEL ALEJANDRO |
| 5 | PRADO SEGURA ROBERTO CARLOS |

---

## 📋 Descripción del Proyecto

Diseño e implementación de un modelo de base de datos relacional normalizado hasta la **Tercera Forma Normal (3FN)** para gestionar la recolección de residuos en urbanizaciones. A partir de datasets CSV con registros de ubicaciones, tipos de residuo y recolecciones, se realizó un proceso completo de modelado, normalización, creación de esquemas SQL, carga de datos y análisis exploratorio con consultas optimizadas.

---

## 🎯 Objetivos

1. Analizar los datos CSV para identificar entidades, atributos y relaciones
2. Aplicar las reglas de normalización hasta 3FN
3. Diseñar un modelo relacional eficiente y sin redundancias
4. Crear scripts SQL de definición de base de datos y tablas
5. Cargar datos con múltiples métodos (INSERT y Load Data Wizard)
6. Responder preguntas de análisis con SQL documentado
7. Elaborar un informe de optimización con índices y EXPLAIN

---

## 📁 Estructura del Repositorio
```
residuos-urbanizaciones/
│
├── data/
│   ├── ubicaciones.csv
│   ├── tipos_residuo.csv
│   ├── recolecciones.csv
│   └── residuos_recolectados.csv
│
├── sql/
│   ├── 01_creacion.sql        # DDL: CREATE DATABASE y tablas
│   ├── 02_insercion.sql       # DML: INSERT INTO ubicaciones
│   └── 03_consultas.sql       # Análisis + EXPLAIN + Índices
│
└── README.md
```

---

## 🗂️ Modelo de Datos (3FN)

| Tabla | PK | Descripción |
|-------|----|-------------|
| `ubicaciones` | id_ubicacion | Zonas residenciales, comerciales o mixtas |
| `tipos_residuo` | id_tipo_residuo | Categorías de residuos (Reciclable, Orgánico, etc.) |
| `recolecciones` | id_recoleccion | Evento de recolección por ubicación |
| `residuos_recolectados` | id_residuo_recolectado | Volumen y separación por recolección y tipo |

---

## ❓ Preguntas de Análisis Respondidas

- ¿Qué tipo de residuo se genera con mayor frecuencia en cada ubicación?
- ¿Los residuos de cocina se están separando correctamente?
- ¿Qué días de la semana tienen mayor volumen de recolección?
- ¿Qué ubicaciones tienen mayor eficiencia en la separación de residuos reciclables?

---

## 🛠️ Herramientas Utilizadas

| Herramienta | Uso |
|-------------|-----|
| MySQL Server 8.0+ | Motor de base de datos |
| MySQL Workbench | Diseño, DDL y Load Data Wizard |
| SQL (DDL / DML) | Creación, inserción y consultas |

---

## 📄 Licencia

Este repositorio fue creado con fines académicos como parte del Proyecto Integrador.
