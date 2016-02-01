Welcome to the nsa-plymouth wiki!

Install:

1. Run install script.
2. run command: sudo update-alternatives --install /lib/plymouth/themes/default.plymouth default.plymouth /lib/plymouth/themes/nsa-plymouth/nsa.plymouth 100
3. select theme: sudo update-alternatives --config default.plymouth
4. Update changes: sudo update-initramfs -u