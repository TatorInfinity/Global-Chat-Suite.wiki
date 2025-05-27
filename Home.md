Welcome to the Global-Chat-Suite wiki!

**Created on:** May 26, 2025
**Development Environment:**

* Developed on a 32-bit Windows 7 machine
* Using Linux Mint as the working environment

---

## Overview

Global Chat Suite is a lightweight peer-to-peer chat program that allows encrypted, obfuscated communication over TCP sockets. It disguises messages inside fake HTTP-like headers to help avoid detection or filtering. It supports chat messages, file transfers, and remote Python code execution/evaluation.

---

## How It Works

* The program listens on a configurable TCP port (default **9009**).
* Users can connect directly to peers via IP and port.
* All communication is sent as JSON data wrapped in randomized fake HTTP headers.
* Multiple message types supported:

  * **chat**: text chat messages
  * **file**: base64-encoded file transfers
  * **pyexec**: remote Python code execution
  * **pyeval**: remote Python expression evaluation

---

## Communication Ports

* **Default Port:** 9009
* You can change the listening port dynamically with `/setport port`.
* Peers connect to each other via IP address and port number.
* Ports must be open on firewalls/routers to allow connections.
* The program supports multiple peers connected simultaneously.

---

## Commands

| Command                      | Description                                                                         |
| ---------------------------- | ----------------------------------------------------------------------------------- |
| `/connect ip[:port]`         | Connect to a peer at the specified IP and port (default is current listening port). |
| `/addcontact name ip[:port]` | Save a contact with a name and address.                                             |
| `/connectuser name[:port]`   | Connect to a saved contact by name, optionally overriding port.                     |
| `/listcontacts`              | List all saved contacts.                                                            |
| `/sendfile filepath`         | Send a file to all connected peers.                                                 |
| `/fakesite domain`           | Set fake domain to disguise traffic headers.                                        |
| `/py code`                   | Run local Python code.                                                              |
| `/pysend code`               | Send Python exec code to connected peers.                                           |
| `/pyevalsend expr`           | Send Python eval code to connected peers.                                           |
| `/myid`                      | Show your unique user ID (UUID).                                                    |
| `/exit`                      | Quit the program.                                                                   |
| `/help`                      | Show all available commands.                                                        |
| `/clear`                     | Clear the terminal screen.                                                          |
| `/status`                    | Show the number of connected peers.                                                 |
| `/savecontacts`              | Save contacts to file.                                                              |
| `/reloadcontacts`            | Reload contacts from file.                                                          |
| `/disconnectall`             | Disconnect from all peers.                                                          |
| `/setport port`              | Change the listening port dynamically.                                              |

---

## Installation & Running

1. Ensure Python 3 is installed.
2. Save the script to a `.py` file.
3. Run on a machine (tested on 32-bit Windows 7 and Linux Mint).
4. The program will start a server on the default port (9009).
5. Use `/help` in the prompt to see commands.

if using package

Global Chat Suite — Easy Debian Installation

Download the installer package

wget -O globalchatsuite.deb "https://github.com/TatorInfinity/Global-Chat-Suite/releases/download/0.1/globalchatsuite0.1.deb"

Install the package

sudo dpkg -i globalchatsuite.deb

Fix missing dependencies (if needed)

sudo apt-get install -f

Run the chat client

globalchatsuite

To uninstall, run sudo apt remove globalchatsuite

The command globalchatsuite starts the app



---

## Technical Details

* Uses Python's `socket` module for TCP connections.
* Threads manage each connected peer for asynchronous messaging.
* Messages are obfuscated with fake HTTP headers to disguise traffic.
* Contacts stored in `contacts.json`.
* Messages and file transfers use JSON serialization and base64 encoding.

---

## Development Notes

* Written and tested on May 26, 2025.
* Designed for portability between Windows and Linux.
* Supports dynamic port changing and peer management.
* Handles errors during file saving and code execution.


