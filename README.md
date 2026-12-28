# i.MX6UL Virtual SoC Platform

NXP i.MX 6UltraLite의 일부 하드웨어 기능을 직접 모델링하는 학습용 가상 SoC 프로젝트.

## 목표

기존 Cortex-A7 명령어 실행 모델과 직접 구현한 SystemC/TLM 버스·GPIO·PWM 모델을 통합하고, 가상 CPU에서 실행하는 작은 Bare-metal 테스트 SW로 검증한다.

완료 후 설명할 목표:
> i.MX6UL의 GPIO·PWM 명세에 기반한 SystemC/TLM 모델을 구현하고, 가상 Cortex-A7에서 실행되는 테스트 SW로 레지스터와 출력 동작을 검증했다.

## 현재 상태

타깃과 2주 개발 범위를 확정한 기획 단계다. 저장소에는 실행 가능한 플랫폼이 아직 없다. 레퍼런스 매뉴얼 본문 확보와 CPU–SystemC 최소 연결 검증이 다음 작업이다.

## 확정한 범위

| 구성 | 개발 방식 |
| --- | --- |
| CPU | 기존 Cortex-A7 실행 엔진 재사용. 명령어 디코더 자체 개발은 범위 밖 |
| CPU 연결 | 게스트의 MMIO 요청을 SystemC/TLM으로 전달하는 연결 계층 구현 |
| 메모리·버스 | 테스트 프로그램 메모리, IP 주소 디코딩과 접근 오류 처리 구현 |
| GPIO | 실제 명세에서 선택한 레지스터·방향·입출력 동작 구현 |
| PWM | 실제 명세에서 선택한 1채널·출력 모드 구현 |
| 테스트 SW | Arm용으로 컴파일한 작은 Bare-metal 바이너리를 가상 CPU에서 실행 |
| 가시화 | 같은 시뮬레이션 시간에 따른 레지스터·트랜잭션·입출력 파형 표시 |

호스트 PC에서 C 함수를 호출하는 시험은 초기 단계의 보조 시험이다. 최종 완료 기준에는 가상 CPU에서 실행되는 Arm 바이너리의 IP 제어가 포함된다.

## 생략과 후속 확장

Boot ROM 실행과 실제 DDR 초기화는 생략하고 테스트 바이너리를 메모리에 직접 적재한다. 캐시·MMU·CPU 사이클 성능·전기적 특성·전체 클록 트리의 정밀 재현은 초기 목표가 아니다. 필요한 클록·핀 설정의 지원 또는 가정은 명시한다.

ADC·인터럽트 확장·Ethernet·Linux 부팅은 후속 단계다. CPU 엔진 선택 시 후속 Linux 지원을 고려하지만, 작은 Bare-metal 실행 경로와 Linux 전체 부팅의 구현 범위는 구분한다.

이는 i.MX6UL 전체 칩 또는 상용 펌웨어와 완전히 호환되는 시뮬레이터라는 의미가 아니다. 구현한 장치·모드·레지스터와 생략한 기능을 기록한다. 부품 옵션별 기능 차이는 정확한 타깃 주문 품번을 확인해 반영한다.

## 구성

- `models/`: 직접 작성할 SystemC/TLM GPIO·PWM 모델
- `platform/`: CPU 연결, 메모리 맵, 버스와 시스템 구성
- `software/`: 타깃 테스트 SW와 드라이버
- `tests/`: 명세 기반 단위·통합 시험
- `dashboard/`: 실제 시뮬레이션 결과의 시각화
- `docs/`: 설계·명세 추적·학습 계획

## 진행 방식

사용자가 직접 환경을 설치하고 작은 예제를 작성·실행한다. 설명 → 사용자 실행 → 결과 확인 → 다음 단계 순서로 진행한다. 완성 코드를 먼저 대량 작성하거나 사용자의 PC 환경을 대신 구성하는 방식은 사용하지 않는다.

- [2주 작업 계획](docs/plan.md)
- [명세 확인 체크리스트](docs/specification-checklist.md)

## 공식 참고 자료

- [i.MX6UL 제품 페이지](https://www.nxp.com/products/i.MX6UL)
- [차량용 데이터시트 IMX6ULAEC](https://www.nxp.com/docs/en/data-sheet/IMX6ULAEC.pdf)
- 제품 페이지의 레퍼런스 매뉴얼 `IMX6ULRM`: 현재 계정 로그인이 필요한 것으로 안내됨. 본문은 아직 확보하지 않음.
- [QEMU의 i.MX6UL 보드 모델](https://www.qemu.org/docs/master/system/arm/mcimx6ul-evk.html): CPU/시스템 구현의 참고 자료. 이 모델의 존재가 SystemC 연동 완료를 의미하지 않음.
