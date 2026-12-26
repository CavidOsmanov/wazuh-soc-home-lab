# Lab topology

```text
[Ubuntu endpoint + Wazuh agent] -- private lab network --> [Wazuh all-in-one server]
                                                            |-- manager
                                                            |-- indexer
                                                            `-- dashboard (lab-only access)
```

Use isolated virtual machines or a trusted private network. Do not publish the dashboard or agent enrollment credentials to the Internet or commit secrets into this repository. Use disposable, non-production systems and synthetic test events.
