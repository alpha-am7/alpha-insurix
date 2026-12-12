# Alpha Insurix

🇬🇧 [Read in English](README.md)

Aplicación de escritorio para Windows que ayuda a un agente de seguros a llevar su operación diaria: clientes, pólizas, renovaciones y comisiones en un solo lugar.

![Pantalla principal](img/poliza.png)

## Qué problema resuelve

Un agente de seguros maneja muchos clientes, cada uno con varias pólizas que vencen en fechas distintas y comisiones que dar seguimiento. Llevar todo en hojas sueltas o en papel hace fácil olvidar una renovación o perder el rastro de una comisión.

Alpha Insurix centraliza esa información en una aplicación local, rápida y sin depender de internet.

## Capturas

| Primer uso: cuenta de administrador | Clientes |
| --- | --- |
| ![Primer uso](img/login.png) | ![Clientes](img/clientes.png) |

| Renovaciones | Comisiones |
| --- | --- |
| ![Renovaciones](img/renovaciones.png) | ![Comisiones](img/comisiones.png) |

*Las capturas usan datos de ejemplo.*

## Funciones

- Gestión de clientes y sus pólizas.
- Control de renovaciones.
- Seguimiento de comisiones.
- Acceso multiusuario con roles de administrador y agente.
- Respaldos automáticos diarios de la base de datos.
- Almacenamiento local en una base de datos SQLite.

## Cómo está hecha

Es una aplicación de escritorio construida con **Electron**: la interfaz y la lógica están en **JavaScript**, y los datos se guardan localmente en **SQLite**. Al no usar un servidor, la información permanece en el equipo de quien la usa.

| Capa | Tecnología |
| --- | --- |
| Aplicación de escritorio | Electron |
| Lenguaje | JavaScript (Node.js) |
| Base de datos | SQLite |
| Plataforma | Windows |

## Estado y próximos pasos

Versión actual: **0.4**, en uso.

Lo que sigue:

- Cifrado de la base de datos.
- Recordatorios de renovación por correo.
- Recordatorios de renovación por WhatsApp.

## Sobre el código

El código fuente y los archivos de base de datos se mantienen privados porque es una herramienta de uso propio y maneja información de clientes. Este repositorio documenta lo que hace y cómo está construida.

---

Autor: Alan Moisés Alfaro Muñoz · [GitHub](https://github.com/alpha-am7)
