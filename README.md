# NixOS module for TH Nürnberg Ohm VPN connection
A module so students of TH Nürnberg who use NixOS can connect to Ohm VPN.

# Installation
1. Clone the repo
2. Place ohm-vpn.nix in /etc/nixos
3. Add `./ohm-vpn.nix` to /etc/nixos/configuration.nix, at the top to imports. So it **may** look like:
```nix
imports = [ 
./hardware-configuration.nix
./ohm-vpn.nix
];
```
4. Add `services.ohmVpn.enable = true;` somewhere in your configuration.nix.
5. Rebuild.

# Usage
See the comments for detailed explanation.
## Connecting:
Run `ohm-vpn-connect`.
Enter your Ohm credentials (for my.ohm).
## Disconnecting:
Run `ohm-vpn-disconnect`
## Check status (is connected or not)
Run `ohm-vpn-status`: exit code 0 means connected, 1 means not connected.

# License
This program is licensed under AGPL-3.0-or-later.
