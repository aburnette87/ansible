# Homelab Ansible

Ansible configuration used to manage my three-node Proxmox homelab and its
Linux guests.

## Current scope

- Proxmox node configuration
- Linux guest administration
- Grafana Alloy deployment
- Locale and package management
- Docker and nested-container configuration
- Centralized logging infrastructure

## Environment

The inventory organizes systems by their infrastructure role, including:

- Proxmox hosts
- Docker guests
- Non-Docker guests
- Media-service guests
- Observability services
