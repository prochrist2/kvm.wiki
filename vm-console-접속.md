# vi /etc/default/grub
GRUB_CMDLINE_LINUX="crashkernel=auto rd.lvm.lv=cl/root rd.lvm.lv=cl/swap console=ttyS0"

# grub2-mkconfig -o /boot/grub2/grub.cfg
# systemctl reboot

# virsh start vm명 --console

