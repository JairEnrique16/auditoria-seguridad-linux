<h1 align="center">🛡️ Proyecto 01: Auditoría de Seguridad de Infraestructura Linux</h1>

<p align="center">
  <b>Reconocimiento, enumeración y evaluación de riesgos sobre Metasploitable 2 desde Kali Linux</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Estado-En%20desarrollo-orange?style=for-the-badge" alt="Estado">
  <img src="https://img.shields.io/badge/Enfoque-Red%20Team-red?style=for-the-badge" alt="Enfoque">
  <img src="https://img.shields.io/badge/Kali%20Linux-557C94?style=for-the-badge&logo=kalilinux&logoColor=white" alt="Kali Linux">
  <img src="https://img.shields.io/badge/Nmap-4682B4?style=for-the-badge" alt="Nmap">
  <img src="https://img.shields.io/badge/VirtualBox-183A61?style=for-the-badge&logo=virtualbox&logoColor=white" alt="VirtualBox">
</p>

---

## 📑 Contenido

- [Descripción](#-descripción)
- [Objetivos](#-objetivos)
- [Entorno de laboratorio](#️-entorno-de-laboratorio)
- [Metodología y progreso](#-metodología-y-progreso)
- [Herramientas](#️-herramientas)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Entregables](#-entregables)
- [Hallazgos principales](#-hallazgos-principales)
- [Aviso legal](#️-aviso-legal)
- [Autor](#-autor)

---

## 📌 Descripción

Proyecto práctico de ciberseguridad con enfoque **Red Team**. No se trata solo de ejecutar Nmap: se realiza una **evaluación de seguridad documentada**, desde el reconocimiento de la red hasta la elaboración de un informe técnico, un informe ejecutivo y recomendaciones de mitigación.

Todo el trabajo se ejecuta dentro de un laboratorio virtual aislado, usando **Kali Linux** como máquina atacante y **Metasploitable 2** como objetivo con vulnerabilidades intencionales.

## 🎯 Objetivos

- Identificar los equipos activos dentro de la red del laboratorio.
- Descubrir puertos TCP abiertos y los servicios que exponen.
- Determinar versiones de servicios e investigar sus vulnerabilidades conocidas.
- Clasificar los hallazgos según su nivel de riesgo.
- Proponer medidas de mitigación claras y priorizadas.
- Documentar todo el proceso con evidencias reproducibles.

## 🖥️ Entorno de laboratorio

| Rol | Sistema | Dirección IP | Red |
|---|---|---|---|
| 🗡️ Atacante | Kali Linux | `<IP de Kali>` | `<modo de red en VirtualBox>` |
| 🎯 Objetivo | Metasploitable 2 | `<IP de Metasploitable>` | `<modo de red en VirtualBox>` |

**Virtualización:** VirtualBox, en una red aislada (sin salida hacia redes reales).

### Diagrama de red

```text
+----------------------+                          +------------------------+
|     KALI LINUX       |                          |    METASPLOITABLE 2    |
|     (Atacante)       |                          |       (Objetivo)       |
|                      |  Red aislada (VirtualBox)|                        |
|  IP: <IP de Kali>    | <----------------------> |  IP: <IP de Metasploit>|
+----------------------+                          +------------------------+
```

## 📋 Metodología y progreso

| # | Fase | Estado | Detalle |
|---|---|---|---|
| 1 | Reconocimiento de la red | ⏳ Pendiente | [Ver carpeta](./01-reconocimiento) |
| 2 | Identificación de equipos activos | ⏳ Pendiente | [Ver carpeta](./02-hosts-activos) |
| 3 | Escaneo de puertos TCP | ⏳ Pendiente | [Ver carpeta](./03-escaneo-puertos) |
| 4 | Identificación de servicios y versiones | ⏳ Pendiente | [Ver carpeta](./04-servicios-versiones) |
| 5 | Enumeración de servicios | ⏳ Pendiente | [Ver carpeta](./05-enumeracion) |
| 6 | Investigación de vulnerabilidades | ⏳ Pendiente | [Ver carpeta](./06-vulnerabilidades) |
| 7 | Evaluación de riesgos | ⏳ Pendiente | [Ver carpeta](./07-evaluacion-riesgos) |
| 8 | Elaboración de recomendaciones | ⏳ Pendiente | [Ver carpeta](./08-recomendaciones) |

> Leyenda: ✅ Completada · 🔄 En curso · ⏳ Pendiente

## 🛠️ Herramientas

| Herramienta | Uso en el proyecto |
|---|---|
| **Kali Linux** | Sistema operativo de auditoría |
| **Nmap** | Descubrimiento de hosts, escaneo de puertos y detección de servicios |
| **VirtualBox** | Virtualización del laboratorio |
| **Metasploitable 2** | Máquina objetivo vulnerable |
| **GitHub** | Documentación y control de versiones |

> Se irán añadiendo más herramientas conforme avance el proyecto.

## 📂 Estructura del repositorio

```text
.
├── README.md
├── 01-reconocimiento/
├── 02-hosts-activos/
├── 03-escaneo-puertos/
├── 04-servicios-versiones/
├── 05-enumeracion/
├── 06-vulnerabilidades/
├── 07-evaluacion-riesgos/
├── 08-recomendaciones/
├── diagramas/
├── evidencias/
└── informes/
    ├── informe-tecnico.md
    └── informe-ejecutivo.md
```

## 📦 Entregables

- [ ] Diagrama de red del laboratorio
- [ ] Inventario de puertos y servicios
- [ ] Matriz de vulnerabilidades
- [ ] Evidencias de los hallazgos
- [ ] Informe técnico
- [ ] Informe ejecutivo
- [ ] Recomendaciones de mitigación

## 🔍 Hallazgos principales

*Esta sección se completará al finalizar la evaluación, con un resumen de la matriz de vulnerabilidades por nivel de riesgo.*

| Riesgo | Cantidad |
|---|---|
| 🔴 Crítico | — |
| 🟠 Alto | — |
| 🟡 Medio | — |
| 🟢 Bajo | — |

## ⚠️ Aviso legal

Este proyecto tiene fines **exclusivamente educativos**. Todas las pruebas se realizan en un laboratorio propio, aislado y controlado, sobre máquinas virtuales diseñadas para prácticas de ciberseguridad.

**No** se debe usar ninguna de estas técnicas contra sistemas o redes sin autorización expresa y por escrito.

## 👤 Autor

**Jair Enrique**
Estudiante de Ingeniería informatica · Ciberseguridad (Red Team)

🔗 [GitHub: JairEnrique16](https://github.com/JairEnrique16)

---

<p align="center"><i>Proyecto personal de aprendizaje · En desarrollo 🚧</i></p>
