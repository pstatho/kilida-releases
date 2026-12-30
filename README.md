# Kilida releases

Test builds of the Kilida Windows agent. These builds are not signed yet.

| Version | Download | SHA-256 |
| --- | --- | --- |
| 0.1.5 | [Kilida.Agent-0.1.5.zip](https://github.com/pstatho/kilida-releases/raw/main/agent/Kilida.Agent-0.1.5.zip) | `e51aad5df8f6d1f55c40774f97a3a83189eef14b8fe6e8dc47c6f1966558a48d` |
| 0.1.4 | [Kilida.Agent-0.1.4.zip](https://github.com/pstatho/kilida-releases/raw/main/agent/Kilida.Agent-0.1.4.zip) | `171b0c67607126827da4063b75d709d970b1d60b98e653ac65a971d67b8d3248` |

The agent does one read-only scan of the machine and saves the result to a JSON file. It installs nothing and sends nothing. From an administrator prompt:

```
.\Kilida.Agent.exe scan
```
