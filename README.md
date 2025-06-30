# Cowrie Honeypot VM

This repository documents setting up a basic SSH honeypot using [Cowrie](https://github.com/cowrie/cowrie) inside an Ubuntu VirtualBox VM. The honeypot is designed to safely capture attacker interactions and log all activity.

## ⭐ Features

- Fake SSH shell on port 2222
- Logs all commands and login attempts
- Easy to monitor logs and simulate attacks

## ⚙️ Quick Start (Summary)

1. Install Ubuntu VM (e.g., in VirtualBox).
2. Clone Cowrie repo and create a Python 3.9 virtual environment.
3. Install dependencies and configure.
4. Start Cowrie: `bin/cowrie start`
5. Connect using SSH to simulate attacks: `ssh -p 2222 root@localhost`
6. Monitor logs: `tail -f var/log/cowrie/cowrie.log`

## 💡 Detailed Setup

See [docs/setup.md](docs/setup.md).

## ⚠️ Disclaimer

This honeypot is meant for educational and research purposes only. Do **NOT** expose it to public networks without proper isolation.
