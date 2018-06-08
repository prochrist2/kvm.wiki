[root@compute images]# pwd
/var/lib/libvirt/images
[root@compute images]# sftp controller
root@controller's password: 
Connected to controller.
sftp> cd /var/lib/libvirt/images/
sftp> ls
CentOS-7-x86_64-Minimal-1804.iso           centos7_by_cli.qcow2                       
sftp> get CentOS-7-x86_64-Minimal-1804.iso
