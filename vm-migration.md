1. NFS 설정(서버)<p>
yum search nfs         (NFS 서버 패키지 설치)<p>
yum install nfs-utils  (NFS Client와 Server 같이 포함되어 있는 설치)<p>

systemctl restart nfs-server<p>
systemctl enable nfs-server<p>

lsof -l -P | grep LISTEN  (nfs-server start 후 rpc.statd, rpc.mount추가됨)<p>

rpm -qc nfs-utils  (nfs-server로 찾으면 안됨. nfs-server는 서비스 이름. Package명으로 찾아야 함)<p>


mkdir /home/kvm/images<p>
vi /etc/exports<p>
/home/kvm/images 192.168.0.10/24(rw,sync,no_root_squash)<p>


exportfs -a   적용(추가)<p>
exportfs      확인<p>
exportfs -v    <p>

systemctl restart nfs-server 수정 내용 적용<p>

systemctl enable nfs-server<p>
systemctl enable rpcbind<p>


2. NFS 설정(Client)<p>
yum install util-linux-ng -y   공유디렉토리 확인<p>
showmount -e 192.168.0.10<p>

mkdir /mnt/nfs<p>
mount -t nfs 192.168.0.10:/home/kvm/images /mnt/nfs<p>


mount   mount 확인<p>
df -h<p>


umount -a 마운트 드라이브 종료<p>

vi /etc/fstab<p>
192.168.0.10:/home/kvm/images /mnt/nfs	nfs	defaults	0 0<p>

shutdown -r now<p>




vm migration <p>
VirtIO Disk -> Advanced option -> Performance options<p>
Cache mode : none<p>
