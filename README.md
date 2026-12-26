# Wazuh SOC Home Lab

![Focus](https://img.shields.io/badge/Focus-SOC%20Operations-173b63) ![Platform](https://img.shields.io/badge/Platform-Wazuh-1e5b9a) ![Status](https://img.shields.io/badge/Status-Learning%20lab-446b8a)

A documented single-node Wazuh learning lab plan with an Ubuntu endpoint and a custom SSH authentication threshold rule. The repository provides configuration and reproducible setup notes; it does not claim that a Wazuh deployment has been run or validated here.

## Objectives

- Understand the manager, indexer, dashboard, and endpoint-agent roles.
- Practice shipping Ubuntu authentication events to a central security platform.
- Add and validate a local threshold rule with Wazuh's own log test utility.

## Requirements

- A virtualization-capable host with adequate memory and disk for Wazuh's current quickstart requirements
- Ubuntu endpoint VM and network connectivity to the Wazuh manager
- Wazuh single-node installation using the official current quickstart
- Administrative access to the lab VMs

Check current hardware and version requirements in the [official Wazuh quickstart](https://documentation.wazuh.com/current/quickstart.html) before installation; they can change between releases.

## Installation and configuration

1. Deploy the all-in-one Wazuh server by following the official [quickstart](https://documentation.wazuh.com/current/quickstart.html). Keep the dashboard private to your lab network; do not expose it publicly.
2. Install and enroll the Wazuh agent on an Ubuntu endpoint using the official [agent deployment guide](https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/index.html).
3. Confirm the endpoint is active in the dashboard and that authentication events are arriving.
4. Review `rules/local_rules.xml`. On the manager, add its rule group to `/var/ossec/etc/rules/local_rules.xml` (merge with existing content; do not overwrite the stock file).
5. Validate a representative event with `/var/ossec/bin/wazuh-logtest`, then restart the manager only after validation: `sudo systemctl restart wazuh-manager`.
6. Review alerts and document the exact Wazuh version, configuration, and results from your own lab.

The sample custom rule assumes failed SSH events match built-in rule ID `5710`; check the installed ruleset and `wazuh-logtest` output for the version you deploy. Keep local rule IDs in the documented custom range and avoid modifying built-in rules.

## Practical implementation

`rules/local_rules.xml` demonstrates a local rule that raises an alert after repeated SSH failure events sharing a source IP within a configured interval. It is an example to validate and tune, not a production detection policy. `docs/lab-topology.md` records the intended lab components.

## Screenshots

No deployment screenshots are included. Capture the manager/agent status and a validated test alert from your own deployment under `docs/screenshots/`; redact addresses, usernames, tokens, and hostnames.

## Results and findings

No deployment results are claimed. Add your Wazuh version, endpoint status, test event, triggered rule ID, timestamps, and limitations after successfully running the lab. A log-test match is not proof that a live attack occurred.

## Lessons learned

Record lessons after deployment. Suggested topics: agent enrollment, log source visibility, rule tuning, alert fidelity, and how system resources constrained the lab.

## License

MIT. See [LICENSE](LICENSE).
