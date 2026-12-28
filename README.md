# aurai-ansible-live-test

Ansible playbook for the AuraAI live test on dev (dev.auraai.ai).

- `junos/show_version.yml` runs `show version` on a Juniper device over netconf. It is read-only: it changes nothing on the device.
- `junos/lab_health.yml` runs seven `show` commands (version, uptime, interfaces, LLDP neighbours, alarms, environment) the same way. It is read-only too.
- This repo holds only these two read-only playbooks on purpose. The orch safety check reads every playbook in a project, so a project must not contain unrelated playbooks.
- Public because the run fetches it without git credentials. Keep it free of secrets.

Webhook live test 2026-11-17: a push to main runs the dev automation.
