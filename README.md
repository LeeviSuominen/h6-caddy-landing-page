# Personal Landing Page with Caddy and Ansible

Automatically deploys a personal landing page using Caddy and Ansible on Debian Linux.

<img width="600" alt="4" src="https://github.com/user-attachments/assets/8f8ada74-a3cd-4d8e-8e16-4f5e8acf83ba" />

## Purpose

This project demonstrates modern configuration management principles:

- Infrastructure as Code
- Single Source of Truth
- Idempotent configuration
- Automated deployment with Ansible

The playbook installs and configures Caddy, deploys a custom landing page and ensures that the service is running. The project can also automatically recover from a broken installation and demonstrates idempotent infrastructure management.

## Features

- Installs Caddy automatically
- Deploys a custom landing page
- Configures Caddy automatically
- Starts and enables the web server
- Restarts Caddy through a handler only when the configuration changes
- Repairs broken installations
- Idempotent state management

## Project Structure

```text
h6-caddy-landing-page
├── LICENSE
├── README.md
├── site.yml
└── roles
    └── caddy
        ├── files
        │   ├── Caddyfile
        │   └── index.html
        ├── handlers
        │   └── main.yml
        └── tasks
            └── main.yml
```

## Requirements

- Debian 13 (trixie) with internet access and a user with `sudo` rights
- Working apt repositories (a standard network install has them by default)

## Installation

Install Git and Ansible:

```
sudo apt update
sudo apt install -y git ansible
```

Clone the repository:

```
git clone https://github.com/LeeviSuominen/h6-caddy-landing-page.git
cd h6-caddy-landing-page
```

Run the playbook (enter your sudo password when asked):

```
ansible-playbook site.yml -K -i localhost, -c local
```

Open the landing page in a browser:

```
http://localhost
```

Or check from the terminal:

```
curl http://localhost
```

Running the playbook again should report `changed=0`, which shows that it is idempotent.

## Troubleshooting

If `apt update` reports a `cdrom://` repository error or `apt install` cannot find `git`, your system was installed from a live ISO and has no network repositories. Replace the contents of `/etc/apt/sources.list` with:

```
deb http://deb.debian.org/debian trixie main
deb http://deb.debian.org/debian trixie-updates main
deb http://security.debian.org/debian-security trixie-security main
```

Then run `sudo apt update` again.

## Demonstration

### Initial deployment

```bash
ansible-playbook site.yml -K -i localhost, -c local
```

### Ansible Role

<img width="428" height="612" alt="uusi yml" src="https://github.com/user-attachments/assets/2446db2a-da14-4414-9464-e41d92e14b94" />



The role installs Caddy, deploys the website files and starts the service.

### Repairing a broken installation

```bash
sudo apt purge caddy
```

<img width="820" height="390" alt="6" src="https://github.com/user-attachments/assets/0da2263a-86fe-496b-bee9-d889292e1ace" />

```bash
ansible-playbook site.yml -K -i localhost, -c local
```

Run the playbook again. It reinstalls Caddy and restores the configuration and the landing page:

### Idempotency

Run the playbook a second time without changing anything:

<img width="1256" height="557" alt="1" src="https://github.com/user-attachments/assets/eee81072-a84b-4080-aed7-2bd68c1c9924" />



```bash
ansible-playbook site.yml -K -i localhost, -c local
```

Expected result:

```text
changed=0
failed=0
```

## Technologies

- Debian 13
- Ansible
- Caddy
- Git
- GitHub

## Author

Leevi Suominen

Haaga-Helia University of Applied Sciences

## License

GNU General Public License v3.0

## References

- Ansible Documentation: https://docs.ansible.com/
- Caddy Documentation: https://caddyserver.com/docs/
