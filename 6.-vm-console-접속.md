 vi /etc/default/grub<p>
GRUB_CMDLINE_LINUX="crashkernel=auto rd.lvm.lv=cl/root rd.lvm.lv=cl/swap console=ttyS0"<p>

 grub2-mkconfig -o /boot/grub2/grub.cfg<p>
 systemctl reboot<p>

 virsh start vm명 --console<p>

