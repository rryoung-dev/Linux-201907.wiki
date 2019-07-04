

1. 부트로더 세팅 - 수동부트/자동부트
* Network 설정 Serial Port 설정 
> auto eth12 
> iface eth12 inet static
> address 192.168.20.90
> netmask 255.255.255.0
> network 192.168.20.0ifconfig 
> broadcast 192.168.20.255
> gateway 192.168.20.1


`/etc/init.d/networking restart`

* Tera Term : 보드용 터미널 프로그램. Setup > Serial Port Setup > speed 115200 
* NFS : 파일시스템을 NFS로 공유함(우분투에서 rootfs 설정)
- 패키지 설치 : `apt-get install nfs-common nfs-kernel-server portmap`
- /etc/exports 파일 수정 `/mywork/rootfs *(rw,sync,no_root_squash,no_all_squash)`
- `/etc/init.d/nfs-kernel-server restart`
 
2. 커널(Zimage) 
  - 타겟 보드에 밀어넣어줘야 함. 용량이 크기때문에 LAN Cable로 연결. TFTP 프로토콜 사용함 
  - TFTP 사용하려면 보드에 세팅해야함 
  - Tera : `tftp zimage` (보드가 클라이언트로 해당 zimage를 요청) 
  - 우분투에 TFTP 서버 세팅


$ sudo apt-get install tftp tftpd
xinetd가 인스톨 되어 있지 않을 경우 xinetd를 인스톨 한다.
$ sudo apt-get install xinetd


$ sudo mkdir /mywork/tftpboot
$ sudo chmod -R 777 tftpboot
==> 안했을 경우 Access violation 될수 있음
==> tftpboot 디렉토리 생성을 / 보다는 특정 디렉토리 생성후 그 내부에 생성하길..

service tftp
{
   disable  = no
   socket_type = dgram
   protocol   =  udp
   wait    =  yes
   port  = 69
   user  = nobody
   server  = /usr/sbin/in.tftpd
   server_args  = -s /mywork/tftpboot
}


- 서비스 재시작
/etc/init.d/xinetd restart
3. 
