# AXI4-Lite Peripheral UVM 검증 & MicroBlaze SoC 통합

LED · 스위치 · 타이머 · 인터럽트를 가진 AXI4-Lite 슬레이브 페리퍼럴을 **UVM으로 검증**하고,
검증한 RTL을 **MicroBlaze SoC에 통합해 Basys3 보드에서 동작 확인**한 프로젝트.

| 항목 | 결과 |
|---|---|
| 주입 버그 검출 | **5 / 5** (프로토콜 · 데이터 · W1C) |
| 기능 커버리지 | **100%** (covergroup) |
| ASSERT 커버리지 | **45.45% → 81.82%** (검사 안 되던 assertion 발견 후 보완) |
| 스코어보드 오판 | **mismatch 44 → 0** (RAL 예상 모델 도입) |
| 회귀 | 설정 6 × 테스트 3 (clean은 seed 5개) = **22회 자동 실행 · ALL GOOD** |
| 보드 | Basys3 (Artix-7), MicroBlaze + AXI INTC, 폴링 · 인터럽트 C 드라이버 |

- Tools: Synopsys VCS · Verdi · URG, Vivado / Vitis 2020.2, Python
- 역할: 검증 코드 핵심부 작성 · 시뮬레이션 · 결과 분석 · SoC 통합 (RTL · 스크립트는 AI 활용, 자세한 분담은 10장)
- 보드 동작 영상: 6. SoC 통합 참고
- 발표 자료: [docs/axi4lite-uvm-verification_presentation.pdf](docs/axi4lite-uvm-verification_presentation.pdf)

## 선택 이유와 목표

**선택 이유**
- AXI4-Lite는 SoC에서 CPU가 주변장치를 제어할 때 널리 쓰는 버스
- 블록 검증에서 끝내지 않고 SoC 통합과 보드 동작까지 한 번에 경험하기 위함

| 목표 | 결과 |
|---|---|
| AXI 규칙과 레지스터 동작을 자동으로 검사하는 UVM 환경 구성 | SVA 8개 + RAL 스코어보드, 회귀 22회 ALL GOOD |
| 검증 환경이 실제로 버그를 잡는지 확인 | 주입 버그 5 / 5 검출 |
| 검사가 실제로 실행됐는지 확인 | 검사되지 않던 assertion 4개 발견, 쓰기 채널 보완으로 ASSERT 81.82% |
| 검증한 RTL을 CPU와 연결해 보드에서 동작 | MicroBlaze에서 폴링·인터럽트 드라이버로 동작 확인 |

---

## 1. DUT 레지스터 맵

| 주소 | 이름 | 접근 | 설명 |
|---|---|---|---|
| 0x00–0x1C | SCRATCH0–7 | RW | 범용 레지스터 |
| 0x20 | LED_OUT | RW | led[15:0] 출력 |
| 0x24 | SW_IN | RO | sw[15:0] 입력 |
| 0x28 | TMR_CTRL | RW | [0] EN, [1] AUTO_RELOAD |
| 0x2C | TMR_LOAD | RW | 타이머 비교값 |
| 0x30 | TMR_COUNT | RO | 카운터 |
| 0x34 | TMR_STATUS | W1C | [0] DONE |
| 0x38 | IRQ_EN | RW | 인터럽트 허용 |
| 0x3C | RESERVED | RAZ/WI | |
| 0x40~ | – | – | SLVERR |

`irq = DONE & IRQ_EN` · 자세한 스펙: `docs/peripheral_spec.md`

## 2. 검증 환경

![UVM structure](images/uvm_structure.png)

- test: `axi_rand_test` · `axi_timer_test` · `axi_pipe_test`
- SVA 8개: AW/W/B/R 채널 VALID 유지 · 데이터 고정 · BRESP 값

| 확인 대상 | 검사기 |
|---|---|
| AXI 핸드셰이크 규칙 | SVA 8개 |
| 레지스터 값 | RAL 스코어보드 |
| 타이머 · W1C · 인터럽트 | directed test (RAL frontdoor, 13 checks) |
| 접근 다양성 | 제약 random + 기능 커버리지 |
| 실제로 검사됐는지 | URG (assertion · code coverage) |
| 버그 검출 능력 | 버그 5종 주입 + regress.py |

## 3. 버그 주입 결과

| 버그 | 내용 | 검출 |
|---|---|---|
| B1 | WSTRB 무시 | 스코어보드 |
| B2 | W가 AW보다 먼저 오면 데이터 손실 | 스코어보드 |
| B3 | BREADY 없이 BVALID 하강 | SVA a_b_hold + Timeout |
| B4 | 잘못된 주소에 OKAY 응답 | 스코어보드 |
| B5 | W1C가 데이터 비트 무시 | timer test만 검출 (random은 놓침) |

![B3 waveform](images/verdi_b3.png)

## 4. 트러블슈팅

### 4-1. 스코어보드 mismatch 44건 (RAL 도입)
- **현상**: clean RTL인데 mismatch 44건
- **원인**: "쓴 값 = 읽은 값" 메모리형 모델 → RO · W1C · RAZ/WI · 하드웨어 변경 값 예측 불가
- **해결**: uvm_reg로 필드별 접근 규칙 정의, volatile 필드(SW · COUNT · DONE)는 비교 제외 후 directed test로 검증
- **결과**: 같은 RTL · seed에서 mismatch 44 → 0

![RAL before](images/ral_before.png)

### 4-2. 에러 0인데 assertion 4개가 실제로 검사 안 됨
- **현상**: URG ASSERT 45.45%, AW/W hold · stable 4개 Real Successes 0 (vacuous pass)
- **원인**: DUT는 항상 READY=1, driver는 한 번에 1개 전송 → VALID=1 · READY=0 대기 상황 미발생
- **해결**: AW · W · B 채널을 스레드로 분리한 `axi_pipe_driver` (write 최대 4개 동시 전송), factory override로 driver만 교체
- **결과**: AW 0 → 70회, W 0 → 43회 실제 검사 (테스트가 센 대기 횟수와 일치), ASSERT 45.45 → 81.82%

| Before | After |
|---|---|
| ![before](images/assert_before.png) | ![after](images/assert_after.png) |

## 5. 회귀 테스트

`sim/regress.py` : 설정 6개(clean, BUG_B1–B5) × 테스트 3개 컴파일 · 실행 → 로그 수치로 PASS · caught · missed 판정 → 마크다운 표 저장

![regress](images/regress.png)

## 6. SoC 통합 (Basys3)

MicroBlaze → AXI Interconnect → `axi_periph_0` (`board/axi_periph.v`, 0x44A0_0000), irq → xlconcat → AXI INTC, UART Lite 115200

![block design](images/block_design.png)

![board](images/board.jpg)

https://github.com/user-attachments/assets/6ed68fff-d82f-4d6c-8c0e-b24eaf0455d9

- `board/main.c` : 폴링 드라이버
- `board/main_irq.c` : 인터럽트 드라이버 (ISR에서 TMR_STATUS에 1을 써서 DONE 클리어, SW14로 IRQ_EN 마스크)

## 7. 실행 방법

```bash
cd sim
make uvm TEST=axi_rand_test SEED=1     # random
make uvm TEST=axi_timer_test           # 타이머 directed
make uvm TEST=axi_pipe_test            # 파이프라인 driver
make uvm TEST=axi_rand_test BUG=BUG_B3 # 버그 주입
python3 regress.py                     # 전체 회귀
```

## 8. 폴더 구조

```
rtl/    DUT (버그 B1~B5 ifdef)
tb/     UVM env, agent, RAL, SVA, coverage, tests/
sim/    Makefile, filelist, regress.py
board/  보드용 RTL, xdc, C 드라이버
docs/   스펙, 검증 계획, 발표 자료(PDF)
images/ README 이미지
```

## 9. 인사이트

- 에러 0은 검증 완료가 아님. 기능 커버리지 100%에서도 assertion 4개는 실제로 한 번도 검사되지 않았음
- random과 directed는 서로 보완 관계. W1C 버그(B5)는 random이 놓치고 타이머 directed test만 검출
- 예상 모델은 레지스터 특성을 알아야 함. RO · W1C · 하드웨어가 바꾸는 값을 구분하지 않으면 정상 RTL도 오류로 판단
- 구조를 나눠 두면 바꾸기 쉬움. factory override로 driver만 교체해 env 수정 없이 새 상황 생성

## 10. 개발 방식 (AI 활용)

RTL과 스크립트는 AI로 작성하고, 검증 코드는 AI가 만든 뼈대와 힌트를 바탕으로 핵심 부분을 직접 채웠습니다.

| 영역 | AI 작성 | 직접 작성 · 수행 |
|---|---|---|
| 스펙 · RTL | 스펙 초안, RTL, 버그 5종 코드 | VCS 시뮬레이션, Basys3 보드 동작 확인 |
| SVA 8개 | AW 채널 규칙 2개 (예시) | W · B · R · BRESP 규칙 6개 (`a_b_hold`가 B3 검출) |
| 타이머 test | 뼈대, 핀 · one-shot 시나리오 | W1C · auto-reload · 인터럽트 마스크 시나리오 (W1C가 B5 검출) |
| monitor · 커버리지 | 뼈대, 예시 coverpoint | W · B · AR · R 핸드셰이크 조건, 레지스터 · WSTRB bins, cross |
| RAL | 모델 뼈대, adapter, 스코어보드 | LED · SW · AUTO · COUNT · DONE 필드 접근 규칙 |
| 파이프라인 driver | 뼈대, AW · B 스레드 | W 스레드, read 분기, factory override |
| 회귀 · SoC | `regress.py`, C 드라이버 | 회귀 22회 실행, Vivado · Vitis 통합 |

**AI 결과물 확인 방법**: 버그 5종 주입으로 검출 능력 확인, SVA로 프로토콜 확인, URG의 실제 검사 횟수(Real Successes)로 vacuous pass 확인

## 11. 한계와 다음 단계
- read 채널도 동시 전송하도록 driver 확장
- AXI GPIO (PG144) · AXI Timer (PG079) 실제 스펙 기준 재검증
- 테스트별 커버리지 merge, 타이머 경계값 시나리오 추가
