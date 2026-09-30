# Anther-Default Plymouth
## The official plymouth theme used by AntherOS
### Developed by Anagh Barnwal

## How to use
If your want to make your own system/OS like AntherOS, run these commands **Note: Only for Debian type users**
### Requirements
```
sudo apt install plymouth plymouth-themes
sudo apt install initramfs-tools git
```
### Codeblock to paste in terminal and run (not in a script file)
```
cat << EOF > install_plymouth.sh
#!/bin/bash
set -e
cd /tmp

git clone https://github.com/anagh9090/Anther-Default-Plymouth.git
cd Anther-Default-Plymouth
sudo mkdir -p /usr/share/plymouth/themes/anther-default
sudo mv * /usr/share/plymouth/themes/anther-default/
cd ..
rm -rf Anther-Default-Plymouth
sudo update-alternatives --install /usr/share/plymouth/themes/default.plymouth default.plymouth /usr/share/plymouth/themes/anther-default/anther-default.plymouth 100
sudo plymouth-set-default-theme anther-default
sudo update-initramfs -u
EOF

chmod +x install_plymouth.sh
./install_plymouth.sh
if [ $? -eq 0 ]; then
  echo "Anther-Default plymouth theme has been applied succesfully."
else
  echo "Failed to set the theme."
fi

rm -rf install_plymouth.sh
```

## If you get an error related to:
* GPU
* Disk
* Grub
* and more...

**I am not responsible then, and I am not responsible for any damaged (if caused) by the plymouth theme I made, and not responsible for any errors.**

**This theme works perfectly on AntherOS, but some users that uses different GPUs and Disks etc, might still get errors, even if they are using AntherOS**
