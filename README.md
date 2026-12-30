# Kilida releases

Test builds of the Kilida Windows agent. These builds are not signed yet.

| Version | Download | SHA-256 |
| --- | --- | --- |
| 0.1.4 | [Kilida.Agent-0.1.4.zip](https://github.com/pstatho/kilida-releases/raw/main/agent/Kilida.Agent-0.1.4.zip) | `171b0c67607126827da4063b75d709d970b1d60b98e653ac65a971d67b8d3248` |

This version does one read-only scan of the machine and saves the result to a JSON file. It installs nothing and sends nothing. From an administrator prompt:

```
.\Kilida.Agent.exe scan
```
