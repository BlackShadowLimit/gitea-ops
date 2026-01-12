# gitea-ops

My personal Gitea + PostgreSQL infrastructure managed via Podman Quadlet.

## Overview
This repository treats the server configuration as code. Instead of manual setup, all service definitions (containers, networks, and environment templates) are version-controlled here.

### 1. Configure Environment
Copy the template and fill in your secrets:
```shell
cp gitea.env.example gitea.env
# vim gitea.env (Edit gitea.env with your credentials)
```

### 2. Deploy via Quadlet
Link the blueprints to your local systemd user directory:
```shell
mkdir -p ~/.config/containers/systemd/
ln -s $(pwd)/*.{container,network} ~/.config/containers/systemd/
```

### 3. Apply Changes
```shell
systemctl --user daemon-reload
systemctl --user restart gitea
```

## Maintenance
SSD Optimization
- Logging: Default logging is set to ERROR or WARN to reduce disk I/O.

- On-Demand: Designed for non-24/7 usage. Hard drives are for using, but efficiency never hurts.

### Troubleshooting
If the service fails to start, check the logs:
```shell
journalctl --user -u gitea -f
```

## File Structure
- `*.container`: Systemd-managed container definitions.
- `*.network`: Isolated bridge network for the stack.
- `gitea.env.example`: Template for required secrets.
- `README.md`: This documentation file.

