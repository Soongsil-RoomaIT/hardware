# hardware

자취방 원격 케어 시스템의 **B. 하드웨어(센서·액추에이터)** 구현입니다.

## 현재 라즈베리파이 시연 구성

- 창문·공기청정기·제습기는 **공용 버튼 서보 1개와 기기별 LED 3개**를 사용합니다. 서보가 누르는 동안 해당 기기의 LED가 켜집니다.
- **DFR0030 창문 터치센서**로 창문 개폐를 확인하고, **MC-38 자석센서**로 문 개폐 상태를 보고합니다. 현재 Pi에서 문 닫기 서보는 미장착입니다.
- **DHT11**은 온습도를, **MQ-2**는 기준을 넘었는지에 대한 디지털 감지값을 보냅니다.

[현재 라즈베리파이 배선](#현재-라즈베리파이-배선) · [Edge Agent 설정과 서비스 실행](https://github.com/Soongsil-RoomaIT/edge_agent#실제-하드웨어로-실행)

## 1. edge_agent와의 약속 (인터페이스)

| API | 동작 |
|---|---|
| `RoomSensorReader.read()` | SHT31 또는 DHT + SCD41 + PMS7003의 `Reading` 반환. 미장착·오류·오래된 값은 `OSError` (`IOError`와 동일) |
| `CachedSensorReader.read()` | 백그라운드에서 수집한 값을 즉시 반환. 초기화 중·고장·유효기간 경과 시 예외 |
| `DHTReader.read()` | 온습도 `PartialReading`. CO₂·PM2.5·PM10은 `None`, JSON에서는 `null` |
| `TouchWindowSensor.position` | `unknown/open/closed`. 설치 검증 전에는 `unknown` |
| `MagneticDoorSensor.position` | MC-38 문 개폐 상태. 설치 검증 후 `open/closed` |
| `HardwareBundle.gas_detected` | MQ-2 감지 `True`, 미감지 `False`, 예열·미설치·읽기 오류 `None` |
| `WindowActuator.position` | `unknown/open/closed/opening/closing/fault` |
| `Actuator.set(bool)` | 백그라운드 동작 요청. 기구가 끝까지 움직이기를 기다리지 않음 |
| `close()` | 작업 중단·GPIO/버스 해제. 소유자가 반드시 호출 |

Edge Agent는 기기 이름 `window`, `air_purifier`, `dehumidifier`, `door`를 사용합니다.
MQ-2는 온습도와 독립적으로 읽고 Edge Agent의 MQTT `sensors.gasDetected`로 전달합니다.
창문 터치센서로 확인한 상태와 완료 ACK는 `stateSource: "SENSOR"`로 보고합니다.

가전 토글 버튼은 시작 상태를 모르면 움직이지 않습니다. `initially_on` 또는 상태 피드백을 제공하세요.
`is_on`은 일부 장치의 상태가 불확실하면 `HardwareFault`를 발생시킵니다.
창문 `is_on=False`만으로 완전 닫힘을 판단하지 말고 `position`을 사용하세요.
실제 서비스 설정은 [Edge Agent README](https://github.com/Soongsil-RoomaIT/edge_agent#실제-하드웨어로-실행)를 참고합니다.

## 2. 부품

| 상태 | 용도 | 지원 부품 | 설명 |
|---|---|---|---|
| 현재 사용 | 온습도 | DHT11 3핀 모듈 | GPIO4. DHT22도 모델 옵션으로 지원 |
| 현재 사용 | 창문 개폐 | DFR0030 터치 | GPIO24. 닫힘 동안 HIGH를 유지하도록 설치 |
| 현재 사용 | 문 개폐 | MC-38 자석 접점 | GPIO23. 닫힘 LOW, 열림 HIGH |
| 현재 사용 | 디지털 가스 감지 | MQ-2 4핀 모듈 | D0를 3.3 V 로직으로 변환해 GPIO25에 연결 |
| 현재 사용 | 창문·가전 버튼 | 공용 서보 1개와 LED 3개 | 서보 GPIO18, LED GPIO17/27/22 |
| 보유했으나 이번 창문 감지에서 미사용 | 거리 | HC-SR04 | 현재 요구에 사용하지 않아 연결하지 않음 |
| 선택/추가 | 정밀 온습도 | SHT31 브레이크아웃 | I2C 0x44 |
| 추가 | CO₂ | SCD41 브레이크아웃 | I2C 0x62, 첫 주기 측정 대기 필요 |
| 추가 | 미세먼지 | PMS7003 + 전용 케이블/어댑터 | UART, atmospheric PM2.5 사용 |
| 추가 | 창문 | DC 기어모터/리니어 액추에이터 + 적합한 드라이버 | 기존 L298N 배선 지원, 리밋 2개 필수 |
| 추가 | 가전 버튼 | SG90/MG90S 등 서보 1개씩 | 공기청정기/제습기 버튼에 탈부착 |
| 추가 | 현관문 모형 | 별도 상태 센서 + 토크 선정한 서보 | 창문 터치센서와 다른 입력(GPIO23) |
| 추가 | 전원/기구 | Pi 전용 전원, 외부 서보/모터 전원, 브래킷·퓨즈·정지 스위치 | 모델/정격을 확인한 뒤 확정 |

모델이 확정되지 않은 기구의 치수·토크·구매 가격을 임의로 확정하지 않았습니다.
실제 현관문은 출입·끼임·대피 문제가 있으므로 먼저 탁상 모형으로 검증합니다.

## 3. 배선 및 하드웨어 구성도

### 현재 라즈베리파이 배선

전원을 끈 뒤 연결합니다. 익스텐션 보드의 GPIO 표시는 BCM 번호입니다.

| 부품 | BCM | 물리 핀 | 연결과 확인 |
|---|---:|---:|---|
| DHT11 DATA | GPIO4 | 7 | VCC 3.3 V, 공통 GND, DATA와 3.3 V 사이 풀업 4.7–10 kΩ |
| DFR0030 창문 터치 출력 | GPIO24 | 18 | VCC 3.3 V, 공통 GND. 닫힌 동안 HIGH, 열린 동안 LOW 유지 확인 |
| MC-38 문 자석 접점 | GPIO23 | 16 | 접점 두 선을 GPIO23과 공통 GND에 연결. 문 닫힘 LOW, 열림 HIGH |
| MQ-2 D0 | GPIO25 | 22 | VCC 5 V, 공통 GND. D0는 레벨 변환 또는 검증한 저항 분압을 거쳐 입력. A0는 비움 |
| 공용 버튼 서보 신호 | GPIO18 | 12 | 서보 정격 전원 사용, Pi와 GND 공통 |
| 창문 LED | GPIO17 | 11 | GPIO → 330 Ω → LED 긴 다리, 짧은 다리 → GND |
| 제습기 LED | GPIO27 | 13 | GPIO → 330 Ω → LED 긴 다리, 짧은 다리 → GND |
| 공기청정기 LED | GPIO22 | 15 | GPIO → 330 Ω → LED 긴 다리, 짧은 다리 → GND |
| 문 LED | GPIO26 | 37 | GPIO → 330 Ω → LED 긴 다리, 짧은 다리 → GND (`door_closer` 사용 시) |

공용 서보는 요청을 하나씩 처리합니다. [코드의 기본 각도](roomcare_hw/actuators/button_panel.py)는 대기 −20°, 누름 85°로 이동 폭 105°입니다. 실제 기구에 연결하기 전에 이동 범위를 확인하세요. `button_panel`과 `door_closer`를 같이 켜면 문 닫기 버튼도 같은 서보로 누릅니다. 자석 센서가 문을 열림으로 볼 때만 누르고, 닫힘은 센서로 확인합니다. 이 구성에서는 문 전용 서보(GPIO13)를 만들지 않으므로 GPIO13은 비워 둡니다.

공용 버튼 패널은 GPIO17/27/22를 LED에 사용하므로 같은 핀을 쓰는 L298N 창문 모터나 직접 제어 LED 프로필과 함께 켤 수 없습니다.

#### MQ-2 분압

테스트한 MH MQ Sensor 모듈에서는 D0 쪽에 10 kΩ 두 개와 4.7 kΩ을 직렬로, GND 쪽에 47 kΩ과 100 kΩ을 병렬로 연결해 GPIO 상태가 바뀌는 것을 확인했습니다.

```text
MQ-2 D0 ──[10 kΩ]──[10 kΩ]──[4.7 kΩ]──●──[47 kΩ]───┐
                                      ├──[100 kΩ]──┴── 공통 GND
                                      └── GPIO25 (물리 22번)
```

모듈의 출력 회로에 따라 분압 후 HIGH가 달라집니다. 위 배선에서는 GPIO의 HIGH/LOW 전환을 확인했으며 실제 전압은 측정하지 않았습니다. 새 모듈을 연결할 때는 적합한 5 V → 3.3 V 레벨 변환기를 쓰거나, 분압점의 전압이 해당 Pi의 입력 사양을 만족하고 3.3 V를 넘지 않는지 측정합니다. MQ-2의 D0 원선은 GPIO에 직접 연결하지 않습니다.

MQ-2는 기본 180초 예열 후 감지 상태를 제공하며, 현재 설정은 LOW를 감지로 해석합니다. 가변저항은 디지털 전환 기준을 조정합니다. 가변저항을 돌려 신호가 전환되는 시험은 배선·전송 확인에 쓰며, 농도나 실제 가스에 대한 감지는 별도로 검증해야 합니다.

#### 공용 버튼 서보 단독 시험

```bash
python examples/test_button_panel.py all --bench-confirmed             # 창문 -> 공기청정기 -> 제습기
python examples/test_button_panel.py all --together --bench-confirmed  # 동시에 보내도 하나씩 눌러야 정상
```

### 모터 창문 구성

- [초보자용 브레드보드 구멍 좌표](docs/dht11_window_touch.md)
- [전체 핀표·전원·구성도·기구 제작](docs/hardware_design.md)
- GPIO27은 창문 모터 IN2입니다. **창문 터치센서는 GPIO24(물리 18번)**입니다.
- 모든 GPIO 신호는 3.3V 기준입니다. 모터·서보는 외부 전원을 사용하고 GND를 공통 연결합니다.
- 창문 터치센서는 전동 창문의 끝점 리밋 스위치 2개를 대체하지 않습니다.

### 직접 제어 LED 시연 자료

SAD v1.4의 LED 전용 프로필은 창문·공기청정기·제습기를 직접 LED로 제어하고 문 모형에 별도 서보를 사용합니다.
[배선·조립 가이드](docs/SAD_V1_4_DEMO.md) · [연동 요구사항](docs/A_INTEGRATION_V1_4.md) · [인수시험 기록표](docs/ACCEPTANCE_V1_4.md)

## 4. 라즈베리파이 설정

Windows PC에서 코드 편집과 모의시험을 할 수 있습니다. 실제 배선과 실행은 Raspberry Pi OS의 40핀 헤더를 기준으로 합니다.
새 가상환경을 만들기 전에 `python3 --version`을 확인하세요. 현재 패키지 설치에는 [Python 3.11 이상](pyproject.toml)이 필요합니다.

```bash
sudo apt update
sudo apt install -y python3-venv python3-pip python3-lgpio i2c-tools
```

전체 센서를 붙일 때만 `sudo raspi-config`에서 I2C를 켜고,
Serial의 로그인 셸은 끄고 시리얼 하드웨어는 켭니다. 변경 후 재부팅하세요.
`i2cdetect -y 1`로 0x44/0x62를 확인하고, PMS의 포트가 `/dev/serial0`인지 확인합니다.
센서 커넥터는 **전원을 끈 상태**에서 연결합니다.

## 5. 설치

```bash
git clone https://github.com/Soongsil-RoomaIT/hardware.git
cd hardware
python3 -m venv --system-site-packages .venv
source .venv/bin/activate
python -m pip install -e '.[hardware]'
```

이미 복제한 폴더라면 다시 clone하지 말고 그 안에서 `git pull --ff-only`로 갱신합니다.
실제 Pi용 Adafruit 라이브러리는 `[hardware]` 옵션에 들어 있습니다.

PC 모의시험은 `python -m pip install -e '.[dev]'`만으로 가능합니다.

## 6. 예제 실행

아래 예제는 `~/hardware/.venv`를 활성화한 Pi SSH에서 실행합니다. Edge Agent 서비스가 GPIO를 사용 중이면 먼저 `sudo systemctl stop edge-agent.service`로 멈추고, 시험 후 `sudo systemctl start edge-agent.service`로 다시 시작합니다.

```bash
# 현재 보유 센서. CO2/PM은 null, 창문은 검증 전 unknown
python examples/read_dht11_window_touch.py

# 실제 창문 닫힘/열림과 지속 출력이 일치하는지 검증한 다음에만
python examples/read_dht11_window_touch.py --verified

# DHT11, MC-38, MQ-2 상태를 함께 확인. 문 닫힘·열림 신호를 먼저 검증
python examples/demo_v14.py monitor --door-verified

# 모든 센서가 있을 때. SHT31 대신 DHT11을 유지하려면 아래 옵션
python examples/read_sensors.py --temperature-model DHT11

# 모터/서보를 기구에서 분리한 시험
python examples/test_actuators.py window open --bench-confirmed
python examples/test_actuators.py purifier on --current off --bench-confirmed
python examples/test_actuators.py dehumidifier off --current on --bench-confirmed

# 별도 현관문 모형: 기본 연속 열림 600초, --delay 3은 실험용
python examples/door_auto_close.py --verified

# PC에서 실제 부품 없이 실행
python examples/simulate_hardware.py
python -m pytest -q
```

Ctrl+C로 종료합니다. 프로그램이 강제 종료되거나 Pi가 멈춘 상황까지 소프트웨어만으로
보장할 수는 없습니다. 모터 전원 정지 장치/하드웨어 리밋은 구성도 문서를 따릅니다.

## 7. 코드 구조

| 위치 | 내용 |
|---|---|
| `roomcare_hw/types.py`, `pins.py` | 데이터 계약, 오류, GPIO 배치 |
| `roomcare_hw/sensors/` | DHT, MQ-2, 터치·자석 접점, SHT31/SCD41/PMS7003 통합, 비동기 캐시 |
| `roomcare_hw/actuators/` | 공용 버튼 서보와 LED, 창문 모터, 가전 버튼, 문 닫기 |
| `roomcare_hw/bundle.py` | 장치 생성·상태 조회·역순 자원 해제 |
| `examples/` | 보유 센서, 전체 센서, 수동 기구 시험, PC 모의시험, Edge 진입점 |
| `tests/` | 실제 하드웨어 없이 오류·시간 초과·동시 명령 검증 |
| `docs/` | 배선, 기구 제작, 요구사항 추적, 인수시험, A 연동 |

## 8. 완료 범위와 남은 실물 작업

- [x] 보유 센서용 실행 코드, 전체 센서 드라이버, 창문·가전·문 드라이버
- [x] 비블로킹 명령, 반복 명령 처리, 시간 초과/모순된 리밋 오류 유지, 종료 처리
- [x] B 하드웨어 구성도·핀표·브레드보드 좌표·기구 제작 순서
- [x] 모의 장치를 이용한 회귀 테스트와 PC 시연
- [x] Pi에서 DHT11, 창문 터치, 문 자석 접점, 버튼 서보와 LED의 동작 확인
- [x] MQ-2 디지털 신호가 Pi에서 백엔드 `gasDetected`로 전달되는 것을 확인
- [ ] 실제 Pi 모델/OS 및 각 부품 모델 확인
- [ ] 실제 배선·신호·온습도/CO₂/PM2.5 교차 확인
- [ ] 창문·가전·현관문 기구 제작과 위치·각도·토크 조정
- [ ] 상태 피드백/끼임 방지/하드웨어 정지 회로 검증
- [ ] A/C/D/E와 MQTT·웹까지 이어지는 5초/10초 요구사항 통합 인수시험

[요구사항 추적표](docs/requirements_traceability.md) · [시험 절차](docs/acceptance.md)
