# Personal Landing Page with Caddy and Ansible

Automatically deploys a personal landing page using Caddy and Ansible on Debian Linux.

## Purpose

This project demonstrates modern configuration management principles:

- Infrastructure as Code
- Single Source of Truth
- Idempotent configuration
- Automated deployment with Ansible

The playbook installs and configures Caddy, deploys a custom landing page and ensures that the service is running. The project can also automatically recover from a broken installation and demonstrates idempotent infrastructure management.

## Screenshot

<img width="940" height="638" alt="4" src="https://github.com/user-attachments/assets/8f8ada74-a3cd-4d8e-8e16-4f5e8acf83ba" />


## Features

- Installs Caddy automatically
- Deploys a custom landing page
- Configures Caddy automatically
- Starts and enables the web server
- Repairs broken installations
- Idempotent state management

## Project Structure

<img width="343" height="197" alt="3" src="https://github.com/user-attachments/assets/4c64b92b-c878-4faa-80cf-d2ae78b95b16" />


```text
h6-caddy-landing-page
├── site.yml
└── roles
    └── caddy
        ├── files
        │   ├── Caddyfile
        │   └── index.html
        └── tasks
            └── main.yml
```

## Installation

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

<img width="557" height="468" alt="2" src="https://github.com/user-attachments/assets/89e96162-5a9e-4930-b568-d95ad00ebcc3" />


The role installs Caddy, deploys the website files and starts the service.

### Repairing a broken installation

```bash
sudo apt purge caddy
```

<img width="820" height="390" alt="6" src="https://github.com/user-attachments/assets/0da2263a-86fe-496b-bee9-d889292e1ace" />

```bash
ansible-playbook site.yml -K -i localhost, -c local
```

Running the playbook again restores the service.

### Idempotency
<img width="1045" height="523" alt="8" src="https://github.com/user-attachments/assets/86bef829-d536-42b4-a847-cc0d5fe1c67c" />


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
