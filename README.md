First download these packages:

```bash
pacman -S power-profiles-daemon libluv lua-luv
pacman -S zram-generator ananicy-cpp cachyos-ananicy-rules inxi
```
Clone the repo and copy the files to the relevant places

Then enable these services

```bash
systemctl enable ananicy-cpp.service
systemctl enable systemd-resolved.service
systemctl enable pci-latency.service
systemctl enable power-profiles-daemon.service
```
Now after the reboot all tweaks will be apllied.
