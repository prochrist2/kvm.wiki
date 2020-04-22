1. HOST
C:\Users\R830>ping 172.25.0.1

Ping 172.25.0.1 32바이트 데이터 사용:
172.25.0.1의 응답: 바이트=32 시간<1ms TTL=128

172.25.0.1에 대한 Ping 통계:
    패킷: 보냄 = 1, 받음 = 1, 손실 = 0 (0% 손실),
왕복 시간(밀리초):
    최소 = 0ms, 최대 = 0ms, 평균 = 0ms
Control-C
^C
C:\Users\R830>ping 172.25.0.2

Ping 172.25.0.2 32바이트 데이터 사용:
요청 시간이 만료되었습니다.
요청 시간이 만료되었습니다.

172.25.0.2에 대한 Ping 통계:
    패킷: 보냄 = 2, 받음 = 0, 손실 = 2 (100% 손실),
Control-C
^C
C:\Users\R830>


2. VM
[root@nova02 ~]# ping 172.25.0.2
PING 172.25.0.2 (172.25.0.2) 56(84) bytes of data.
64 bytes from 172.25.0.2: icmp_seq=1 ttl=128 time=0.308 ms
c^C
--- 172.25.0.2 ping statistics ---
1 packets transmitted, 1 received, 0% packet loss, time 0ms
rtt min/avg/max/mdev = 0.308/0.308/0.308/0.000 ms
[root@nova02 ~]# ping 172.25.0.1
PING 172.25.0.1 (172.25.0.1) 56(84) bytes of data.
64 bytes from 172.25.0.1: icmp_seq=1 ttl=128 time=0.279 ms
64 bytes from 172.25.0.1: icmp_seq=2 ttl=128 time=0.693 ms
^C
--- 172.25.0.1 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 1001ms
rtt min/avg/max/mdev = 0.279/0.486/0.693/0.207 ms
[root@nova02 ~]# 
