# Alpha Insurix

🇪🇸 [Leer en español](README.es.md)

A Windows desktop application that helps an insurance agent run their daily work: clients, policies, renewals and commissions in one place.

![Policies screen](img/poliza.png)

## The problem it solves

An insurance agent handles many clients, each with several policies that expire on different dates and commissions that need to be tracked. Keeping everything in loose spreadsheets or on paper makes it easy to miss a renewal or lose track of a commission.

Alpha Insurix brings all of that into a single local, fast application that works without an internet connection.

## Screenshots

| First run: administrator account | Clients |
| --- | --- |
| ![First run](img/login.png) | ![Clients](img/clientes.png) |

| Renewals | Commissions |
| --- | --- |
| ![Renewals](img/renovaciones.png) | ![Commissions](img/comisiones.png) |

*Screenshots use sample data.*

## Features

- Client and policy management.
- Renewal tracking.
- Commission tracking.
- Multi-user access with administrator and agent roles.
- Automatic daily database backups.
- Local storage in a SQLite database.

## How it is built

It is a desktop application built with **Electron**: the interface and logic are written in **JavaScript**, and data is stored locally in **SQLite**. Since it does not use a server, the information stays on the user's computer.

| Layer | Technology |
| --- | --- |
| Desktop application | Electron |
| Language | JavaScript (Node.js) |
| Database | SQLite |
| Platform | Windows |

## Status and next steps

Current version: **0.4**, in use.

Next up:

- Database encryption.
- Renewal reminders by email.
- Renewal reminders by WhatsApp.

## About the code

The source code and database files are kept private because this is a tool for personal use that handles client information. This repository documents what it does and how it is built.

---

Author: Alan Moisés Alfaro Muñoz · [GitHub](https://github.com/alpha-am7)
