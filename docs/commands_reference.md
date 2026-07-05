# 전체 CLI 설정 명령어 모음

프로젝트에서 최종 확정된 라우터/스위치 설정 명령어 전체를 정리한 문서입니다.

---

## R1 (사이트 A, Router-on-a-Stick)

```
enable
configure terminal
hostname R1

interface Ethernet1/3
 no shutdown
!
interface Ethernet1/3.10
 encapsulation dot1Q 10
 ip address 172.16.0.1 255.255.248.0
!
interface Ethernet1/3.20
 encapsulation dot1Q 20
 ip address 172.16.8.1 255.255.248.0

interface Ethernet1/0
 ip address 172.16.30.1 255.255.255.248
 ip ospf cost 10
 no shutdown
!
interface FastEthernet0/0
 ip address 172.16.30.9 255.255.255.248
 ip ospf cost 100
 no shutdown

! ACL: VLAN10(사원) -> 사이트C 관리자(VLAN20) 차단
ip access-list extended BLOCK_USER_TO_ADMIN
 deny ip 172.16.0.0 0.0.7.255 172.16.26.0 0.0.1.255
 permit ip any any
!
interface Ethernet1/3.10
 ip access-group BLOCK_USER_TO_ADMIN in

router ospf 1
 network 172.16.0.0 0.0.7.255 area 1
 network 172.16.8.0 0.0.7.255 area 1
 network 172.16.30.0 0.0.0.7 area 0
 network 172.16.30.8 0.0.0.7 area 0

end
write memory
```

---

## R2 (사이트 B, Router-on-a-Stick + 백본 중계 + 디폴트 라우트)

```
enable
configure terminal
hostname R2

interface Ethernet1/3
 no shutdown
!
interface Ethernet1/3.10
 encapsulation dot1Q 10
 ip address 172.16.16.1 255.255.252.0
!
interface Ethernet1/3.20
 encapsulation dot1Q 20
 ip address 172.16.20.1 255.255.252.0

! R1 방향 (E)
interface Ethernet1/1
 ip address 172.16.30.2 255.255.255.248
 ip ospf cost 10
 no shutdown
!
interface FastEthernet0/1
 ip address 172.16.30.10 255.255.255.248
 ip ospf cost 100
 no shutdown

! R3 방향 (F)
interface Ethernet1/0
 ip address 172.16.30.17 255.255.255.248
 ip ospf cost 10
 no shutdown
!
interface FastEthernet0/0
 ip address 172.16.30.25 255.255.255.248
 ip ospf cost 100
 no shutdown

! R5(인터넷 게이트웨이) 방향
interface Ethernet1/2
 ip address 172.16.30.57 255.255.255.252
 no shutdown

! 분할 라우팅: 정적 디폴트 + OSPF 재배포
ip route 0.0.0.0 0.0.0.0 172.16.30.58

router ospf 1
 network 172.16.16.0 0.0.3.255 area 2
 network 172.16.20.0 0.0.3.255 area 2
 network 172.16.30.0 0.0.0.7 area 0
 network 172.16.30.8 0.0.0.7 area 0
 network 172.16.30.16 0.0.0.7 area 0
 network 172.16.30.24 0.0.0.7 area 0
 network 172.16.30.56 0.0.0.3 area 0
 default-information originate

end
write memory
```

---

## R3 (사이트 C, SVI 업링크 + 백본 중계)

```
enable
configure terminal
hostname R3

! SW2(SVI) 업링크 - routed port
interface Ethernet1/3
 ip address 172.16.30.49 255.255.255.252
 no shutdown

! R2 방향 (F)
interface Ethernet1/1
 ip address 172.16.30.18 255.255.255.248
 ip ospf cost 10
 no shutdown
!
interface FastEthernet0/1
 ip address 172.16.30.26 255.255.255.248
 ip ospf cost 100
 no shutdown

! R4 방향 (G)
interface Ethernet1/0
 ip address 172.16.30.33 255.255.255.248
 ip ospf cost 10
 no shutdown
!
interface FastEthernet0/0
 ip address 172.16.30.41 255.255.255.248
 ip ospf cost 100
 no shutdown

router ospf 1
 network 172.16.30.48 0.0.0.3 area 3
 network 172.16.30.16 0.0.0.7 area 0
 network 172.16.30.24 0.0.0.7 area 0
 network 172.16.30.32 0.0.0.7 area 0
 network 172.16.30.40 0.0.0.7 area 0

end
write memory
```

---

## R4 (사이트 D, SVI 업링크)

```
enable
configure terminal
hostname R4

! SW3(SVI) 업링크 - routed port
interface Ethernet1/3
 ip address 172.16.30.53 255.255.255.252
 no shutdown

! R3 방향 (G)
interface Ethernet1/1
 ip address 172.16.30.34 255.255.255.248
 ip ospf cost 10
 no shutdown
!
interface FastEthernet0/1
 ip address 172.16.30.42 255.255.255.248
 ip ospf cost 100
 no shutdown

router ospf 1
 network 172.16.30.52 0.0.0.3 area 4
 network 172.16.30.32 0.0.0.7 area 0
 network 172.16.30.40 0.0.0.7 area 0

end
write memory
```

---

## R5 (인터넷 게이트웨이 시뮬레이션)

```
enable
configure terminal
hostname R5

interface FastEthernet0/0
 ip address 172.16.30.58 255.255.255.252
 no shutdown

interface Loopback0
 ip address 8.8.8.8 255.255.255.255

! 내부망(172.16.0.0/16) 반환 경로
ip route 172.16.0.0 255.255.0.0 172.16.30.57

end
write memory
```

---

## SW0 (사이트 A, L2 / Router-on-a-Stick)

```
enable
configure terminal
hostname SW0

vlan 10
 name USERS
exit
vlan 20
 name ADMIN
exit

interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20

interface GigabitEthernet0/1
 switchport mode trunk

end
write memory
```

*(SW1도 동일한 패턴, VLAN 이름/포트 배정 동일)*

---

## SW2 (사이트 C, L3 / SVI)

```
enable
configure terminal
hostname SW2

ip routing

vlan 10
 name USERS
exit
vlan 20
 name ADMIN
exit

interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20

interface Vlan10
 ip address 172.16.24.1 255.255.254.0
 no shutdown
!
interface Vlan20
 ip address 172.16.26.1 255.255.254.0
 no shutdown

! R3와 연결 - routed port
interface GigabitEthernet0/1
 no switchport
 ip address 172.16.30.50 255.255.255.252
 no shutdown

end
write memory
```

*(SW3도 동일한 패턴, IP만 사이트 D 대역으로 변경: Vlan10=172.16.28.1/24, Vlan20=172.16.29.1/24, 업링크=172.16.30.54/30)*

---

## 검증용 확인 명령어 모음

```
show ip interface brief
show ip route
show ip route ospf
show ip ospf neighbor
show vlan brief
show interfaces trunk
show access-lists
show ip interface Ethernet1/3.10
show run | section router ospf
show run | include ip route
```

## 장애 우회 테스트 명령어

```
! 주 링크(E-1) 차단
interface Ethernet1/0
 shutdown

! 복구
interface Ethernet1/0
 no shutdown
```

## OSPF 강제 재수렴 (설정 변경 후 즉시 반영 안 될 때)

```
clear ip ospf process
```
