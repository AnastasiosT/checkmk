# Checkmk tools and extensions

Scripts, plugins and packages I built while working with Checkmk in real environments:
customer workshops, support cases and lab tests.

| Folder | What's inside |
| --- | --- |
| `REST-API/` | Python scripts for the Checkmk REST API, e.g. creating distributed site connections in bulk |
| `livestatus/` | Livestatus scripts for distributed setups, e.g. host and service counts across all remote sites |
| `localchecks/` | Local checks and agent plugins (Bash, PowerShell): CPU, firewall, pending reboot, OS labels, piggyback, host labels |
| `checkmk/plugins/ruckus/` | SNMP check plugin for Ruckus devices with a ruleset (Checkmk 2.3+ APIs `cmk.agent_based.v2` / `cmk.rulesets.v1`), plus an SNMP walk for testing |
| `nagios_plugins/` | Classic Nagios-style plugins, incl. an API check and a dummy plugin as a template |
| `alert_handler/` | Alert handlers for automatic acknowledgement and service restart |
| `*.mkp` | Extension packages: `rename_rrd` (several versions) and DB2 |

## Usage

- **Local checks** go to `/usr/lib/check_mk_agent/local/` on the monitored host (Windows: `C:\ProgramData\checkmk\agent\local\`).
- **Agent plugins** go to `/usr/lib/check_mk_agent/plugins/`.
- **Check plugins** go to `~/local/lib/python3/cmk_addons/plugins/` on the Checkmk site.
- **MKPs** can be installed via *Setup > Extension packages* or `mkp add <file>` and `mkp enable`.
- **Alert handlers** go to `~/local/share/check_mk/alert_handlers/`.

## Disclaimer

Personal projects, not official Checkmk software. Tested on Checkmk 2.x lab sites,
use at your own risk.
