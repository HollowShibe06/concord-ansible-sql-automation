# Concord + Ansible Automation Demo (Generic)

Generic, sanitized example of a Concord (KITT) pipeline that drives Ansible
playbooks against Windows hosts. All org names, secrets, hostnames, and
company-specific service names have been replaced with placeholders.

## Layout

- `concord.yml` — Concord flow definitions and cron triggers.
- `playbooks/db_query.yml` — runs an arbitrary SQL query over WinRM via
  `Invoke-Sqlcmd` and returns the result as JSON.
- `playbooks/service_info.yml` — read-only Windows service status check.
- `playbooks/win_services.yml` — start/stop/restart a set of Windows
  services.
- `playbooks/win_delete.yml` — remove a file or directory on a Windows host.

## Flows

- `run_db_query` — example of running a SQL query and branching on the
  result.
- `check_services` / `monitor_services` — polls service status, restarts
  anything that's down, and notifies a webhook if services are still down
  after the restart attempt.
- `notify_webhook` — generic HTTP POST notification helper.
- `cleanup_webapp` — removes a path on a target host.

## Secrets

This demo expects two Concord secrets under an org named `MY_ORG`:

- `automation_creds` — Windows credentials used for WinRM connections.
- `notification_webhook_url` — a webhook URL (e.g. Teams/Slack incoming
  webhook) used for notifications.

Replace `MY_ORG`, the inventory hostnames, and the `service_map` entries
in the playbooks with values specific to your environment.
