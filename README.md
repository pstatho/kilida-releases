# Kilida releases

Test builds of the Kilida Windows agent. From 0.5.0 the builds are signed by Crestline IT Services Inc.; earlier ones have no code signature. From 0.3.0 the agent updates itself, and only to releases signed with the Kilida release key.

| Version | Download | SHA-256 |
| --- | --- | --- |
| 0.5.0 | [Kilida.Agent-0.5.0.zip](https://github.com/pstatho/kilida-releases/raw/main/agent/Kilida.Agent-0.5.0.zip) | `cf76431b593bcad8581284d2dd537c8b0e69021c58b9aa85aae59c54e56522ae` |
| 0.4.0 | [Kilida.Agent-0.4.0.zip](https://github.com/pstatho/kilida-releases/raw/main/agent/Kilida.Agent-0.4.0.zip) | `e05264a457a63434edce4c3d160491786a2ebb3e870ddab22330f1b341ad6279` |
| 0.3.1 | [Kilida.Agent-0.3.1.zip](https://github.com/pstatho/kilida-releases/raw/main/agent/Kilida.Agent-0.3.1.zip) | `cbf3bb391a24436822229672249de576e0bd556ce062950ef63aa1400cb08eea` |
| 0.3.0 | [Kilida.Agent-0.3.0.zip](https://github.com/pstatho/kilida-releases/raw/main/agent/Kilida.Agent-0.3.0.zip) | `26f06ee77c053b9a16c20b8cf14e47cbcd784df7b7ac87923342e5a196901800` |
| 0.2.0 | [Kilida.Agent-0.2.0.zip](https://github.com/pstatho/kilida-releases/raw/main/agent/Kilida.Agent-0.2.0.zip) | `1f0e2ec4973c2695bb2f76c171967d10b1289392b741ea545b142e0b97f9f3f2` |
| 0.1.5 | [Kilida.Agent-0.1.5.zip](https://github.com/pstatho/kilida-releases/raw/main/agent/Kilida.Agent-0.1.5.zip) | `e51aad5df8f6d1f55c40774f97a3a83189eef14b8fe6e8dc47c6f1966558a48d` |
| 0.1.4 | [Kilida.Agent-0.1.4.zip](https://github.com/pstatho/kilida-releases/raw/main/agent/Kilida.Agent-0.1.4.zip) | `171b0c67607126827da4063b75d709d970b1d60b98e653ac65a971d67b8d3248` |

The agent is read-only: it reports patch status and never installs patches. Run it from an administrator prompt.

```
.\Kilida.Agent.exe scan                 Scan once and save the result to a JSON file. Sends nothing
.\Kilida.Agent.exe enroll <url> <code>  Connect to a Kilida portal and install the service (0.2.0 and later)
.\Kilida.Agent.exe install              Replace the installed version and keep the enrollment (0.3.0 and later)
.\Kilida.Agent.exe uninstall            Remove the service and everything the agent stored (0.2.0 and later)
```
