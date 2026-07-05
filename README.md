# 멀티 사이트 엔터프라이즈 네트워크 프로젝트

VLSM, OSPF 멀티에어리어, VLAN(Router-on-a-Stick/SVI 혼합), ACL, 분할 라우팅을 통합 구현한 Cisco Packet Tracer 프로젝트입니다.

## 전체 토폴로지

![토폴로지](images/topology_diagram.png)

## VLAN 구조 비교 (Router-on-a-Stick vs SVI)

![VLAN 비교](images/vlan_comparison_diagram.png)

## 구성 요소

- 4개 사이트(A~D) + 백본(이중 링크, OSPF Cost 기반 주/부 경로)
- OSPF 멀티에어리어 구조 (Area 0 백본 + Area 1~4 사이트)
- Router-on-a-Stick(사이트 A, B) / SVI(사이트 C, D) 혼합 구성
- ACL을 통한 VLAN 간 접근 제어 (관리자 자원 보호)
- 정적 + 동적 라우팅을 결합한 분할 라우팅 (디폴트 라우트, R5 인터넷 게이트웨이 시뮬레이션)
- Wireshark(Packet Tracer Simulation Mode) 기반 MAC 주소 갱신, VLAN 태깅, ACL 차단, OSPF Hello 패킷 분석

## IP 주소 체계 요약

| 구분 | CIDR | 비고 |
|---|---|---|
| Network A (VLAN10/20) | 172.16.0.0/20 | IP 4,000개 요구사항 |
| Network B (VLAN10/20) | 172.16.16.0/21 | IP 2,000개 요구사항 |
| Network C (VLAN10/20) | 172.16.24.0/22 | IP 1,000개 요구사항 |
| Network D (VLAN10/20) | 172.16.28.0/23 | IP 500개 요구사항 |
| 백본 이중 링크 (E, F, G) | 172.16.30.0/24 내 /29 대역 | 각 구간 주/부 링크 |

## 폴더 구조

```
network-project/
├── README.md
├── images/
│   ├── topology_diagram.png
│   └── vlan_comparison_diagram.png
├── docs/
│   ├── 네트워크_프로젝트_보고서.docx
│   └── troubleshooting_report.md
└── topology/
    └── project.pkt
```

## 문서

- [프로젝트 보고서](docs/네트워크_프로젝트_보고서.docx) — 설계, 구현, 검증, 트러블슈팅 전체 정리
- [트러블슈팅 정리](docs/troubleshooting_report.md) — 구축 과정에서 발생한 문제와 해결 과정

## 사용 환경

- Cisco Packet Tracer
- 라우터: Cisco 2811 (일부 확장 모듈 NM-4E 추가)
- 스위치: Catalyst 2960 (L2), Catalyst 3560 (L3, SVI)
