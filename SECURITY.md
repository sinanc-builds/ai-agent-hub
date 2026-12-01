# Security

## Deployment model

AI Agent Hub is designed to run inside a **trusted home network only**.

- There is **no inbound port forwarding**. The platform is not exposed to the public internet.

## Host-level access

The web terminal and access to the Docker socket give **host-level control** over the server. They are therefore restricted to the most privileged roles and are intended for super-admin use only. Accounts with these rights should be kept to a minimum.

## Built-in safeguards

- Role-based access control with fine-grained permissions
- Short-lived access tokens with refresh token rotation
- Temporary lockout after repeated failed logins
- Per-user rate limits and token budgets
- Approval queue for actions that change the system
- Audit log of logins, permission changes and system actions

## Scope

This document describes how the platform is meant to be operated. It makes no claim of conformity with any security standard or regulation.

## Reporting

If you notice a security issue in this documentation or the images, please contact the authors via GitHub.
