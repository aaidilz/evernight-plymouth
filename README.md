## Tema Plymouth: evernight

Tema boot Plymouth evernight dance
![evernight](progress-1.png)

```bash
#debian based
#first time installation

# copy theme files to plymouth themes directory
sudo cp -r evernight /usr/share/plymouth/themes/

# set evernight as default plymouth theme
sudo update-alternatives --install /usr/share/plymouth/themes/default.plymouth default.plymouth /usr/share/plymouth/themes/evernight/evernight.plymouth 100

# select evernight theme
sudo update-alternatives --config default.plymouth

# update initramfs to apply changes
sudo update-initramfs -u
```