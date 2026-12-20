# raspberry-pi-homelab-practice
A practice repository for documenting and verifying basic Raspberry Pi home-lab operations.


## Check network connectivity

Run these read-only commands on the Pi when it cannot reach another service:

```sh
ip -br addr
ip route show default
getent ahosts example.com
```

Check that the expected interface has an address and that a default route exists if the Pi needs to reach another network. The last command checks hostname resolution through the system resolver. If a known service responds by IP but fails by name, investigate name resolution before changing network settings.
