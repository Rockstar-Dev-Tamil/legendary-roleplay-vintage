# LEGENDARY ROLEPLAY — THE VINTAGE

<p align="center">
  <strong>Preserving the legacy of Legendary Roleplay.</strong>
  <br />
  An open-source release of the vintage SA-MP roleplay gamemode.
</p>

---

## About

**Legendary Roleplay – The Vintage** is the archived version of Legendary Roleplay, a multiplayer roleplay project developed for **GTA: San Andreas Multiplayer (SA-MP)** using the **Pawn scripting language**.

This repository contains the original gamemode source and associated server resources from the vintage release.

The project is being made publicly accessible to preserve its development history and give the SA-MP community an opportunity to explore the codebase, learn from its implementation, experiment with its systems, and contribute improvements.

This release represents a snapshot of the original project, not a promise of ongoing production server support.

## Project Overview

| Detail | Information |
|---|---|
| Project | Legendary Roleplay |
| Release | The Vintage(v2.5) |
| Platform | GTA: San Andreas Multiplayer |
| Framework | SA-MP |
| Language | Pawn |
| Database | MySQL |
| Repository Status | Public / Vintage Release |

## Repository Structure

```text
legendary-roleplay-vintage/
│
├── gamemodes/          # Pawn gamemode source and compiled scripts
├── filterscripts/      # Additional server filterscripts
├── pawno/              # Pawn compiler and development tools
├── plugins/            # SA-MP server plugins
│
├── server.cfg          # Server configuration
├── s1223_lrp.sql       # MySQL database dump
├── announce            # Server announcement configuration
│
├── LICENSE             # Included SA-MP license information
└── README.md           # Project documentation
```

Additional server files and resources are included in the repository.

## Technology Stack

- **SA-MP:** Multiplayer server platform.
- **Pawn:** Gamemode and filterscript, scripting language.
- **MySQL:** Persistent database storage.
- **SA-MP Plugins:** Extended server functionality and native integrations.

## Getting Started

### Prerequisites

Before attempting to run the server, you will need:

- GTA: San Andreas (PC).
- SA-MP server runtime compatible with the gamemode.
- Pawn compiler (Pawno).
- MySQL server.
- Required SA-MP plugins and their dependencies.
- Compatible plugin versions and Pawn include files.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Rockstar-Dev-Tamil/legendary-roleplay-vintage.git
```

**2. Navigate to the project**

```bash
cd legendary-roleplay-vintage
```

**3. Configure the database**

Set up a MySQL database and review the provided SQL dump.

Configure your database connection settings in the gamemode before starting the server.

**4. Configure the server**

Review `server.cfg` and update the following according to your environment:

- Server hostname
- Server port
- RCON configuration
- Gamemode
- Filterscripts
- Plugin configuration

Never use publicly exposed credentials in a production environment.

**5. Compile the gamemode**

Open the relevant `.pwn` source file using Pawno, configure the required includes, and compile it into an `.amx` gamemode.

**6. Start the server**

Once the runtime, plugins, database and configuration are correctly set up, launch the SA-MP server.

> Note: The repository is an archival release. Additional dependency configuration and compatibility work may be necessary before it runs successfully on a fresh environment.

## Contributing

Contributions and community involvement are welcome.

If you want to improve the project:

1. Fork the repository.
2. Create a branch for your changes.
3. Make your modifications.
4. Test your changes.
5. Submit a Pull Request describing your contribution.

Please keep contributions focused and document significant changes.

## Project Status

**Vintage Release — Archived Codebase**

This repository preserves a previous version of Legendary Roleplay.

It is shared for code exploration, learning, preservation and community development. The original code may contain outdated implementations, deprecated dependencies and compatibility issues.

## Disclaimer

Legendary Roleplay is an independent community project.

Grand Theft Auto, Grand Theft Auto: San Andreas and SA-MP are trademarks or software associated with their respective owners. This project is not affiliated with, endorsed by, or sponsored by Rockstar Games, Take-Two Interactive or the SA-MP team.

Third-party plugins, libraries and assets remain subject to their respective licenses and ownership rights.

## License

Please refer to the [LICENSE](LICENSE) file for the included licensing information.

The licensing terms of the original gamemode, third-party components and SA-MP software should be considered separately.

---

<p align="center">
  <strong>LEGENDARY ROLEPLAY</strong>
  <br />
  <em>Preserving the past. Empowering the community.</em>
</p>
