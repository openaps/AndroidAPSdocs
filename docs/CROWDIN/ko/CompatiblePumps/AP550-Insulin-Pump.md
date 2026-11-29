# AP550 인슐린 펌프

_인슐린 펌프 uAP 550S_

_이 안내는 uAP 550S를 사용할 때 AAPS와 펌프를 설정하는 방법입니다. 드라이버는 Bluetooth LE로 펌프와 통신합니다._

펌프는 일반 **AAA 건전지**를 사용합니다.

(AP550-Insulin-Pump-pairing-pump)=
## 펌프 페어링

* AAPS 홈 화면에서 왼쪽 위의 햄버거 메뉴를 누르고 **구성 관리자**로 이동하십시오.
* 펌프 부분에서 **AP550**을 선택하십시오. ![AAPS AP550 구성 관리자](../images/AP550/configureBuilder.jpg)
* AP550 개요 화면이 열립니다. 다음과 같이 표시된 연결 카드를 누르십시오: **"인슐린 펌프가 연결되지 않음"**. 아래쪽의 **"페어링"** 버튼을 눌러도 됩니다.

  ![AAPS AP550 개요, 페어링 안 됨](../images/AP550/unbound.jpg)

* 페어링 마법사가 시작됩니다. 펌프를 찾는 방법은 두 가지입니다:

  1. **스캔** — 마법사가 15초 동안 주변의 펌프를 찾고, 이름과 일련번호로 목록을 보여 줍니다(펌프 일련번호는 뒷면 라벨에 있습니다). 목록에서 사용자의 펌프를 누르십시오.
  2. **QR 코드** — "QR 코드 스캔"을 누르고 카메라를 **펌프 뒷면**의 QR 코드에 대십시오. QR 코드에는 모델과 일련번호가 들어 있습니다. 그다음 AAPS는 이 일련번호의 펌프를 찾을 때까지 스캔합니다.

  ![AP550 페어링 마법사, 스캔](../images/AP550/pair.jpg)

* AAPS가 펌프에 연결합니다("블루투스 연결 중...").
* **펌프에 표시된 6자리 페어링 코드를 입력하십시오.** 펌프에서도 코드를 확인해야 합니다. 휴대폰과 자동차 오디오처럼 일반적인 블루투스 페어링과 같은 방식입니다. ![AP550 페어링 코드 입력](../images/AP550/Enter_pairing_code.jpg)
* 코드가 틀리면 한 번 더 시도할 수 있습니다. 두 번째로 코드가 틀리면 연결이 끊어지고, 스캔 단계부터 다시 시작해야 합니다.
* 페어링에 성공하면 "펌프 페어링 성공"이 표시됩니다. 확인을 눌러 개요 화면으로 돌아가십시오.

## 펌프 조작

펌프의 메뉴에 들어가는 기본 비밀번호는 **211**입니다.


### 펌프 잠금 해제

1. **화면의 원을 두 번 누르면** 화면이 켜집니다.
2. **잠금 해제 버튼**을 누르십시오.
3. **위로 밀어** 잠금을 해제하십시오. ![AP550 펌프 잠금 해제](../images/AP550/unlock_the_pump.jpg)

### 펌프 버튼

아래 표는 AP550 펌프의 일반적인 버튼과 각 버튼의 기능을 보여 줍니다. 한 화면 사진에 여러 버튼이 함께 있을 수 있습니다. 이 경우 사진이 여러 행에 걸쳐 있고, 각 버튼은 설명 행을 따로 가집니다.

<table>
  <tr>
    <th>버튼</th>
    <th>설명</th>
  </tr>

  <!-- Group 1: one screenshot containing 4 buttons -->
  <tr>
    <td rowspan="4"><img src="../images/AP550/page-1.jpg" alt="버튼"></td>
    <td>1: Stop pump Injection (펌프 주입 정지)</td>
  </tr>
  <tr><td>2: bolus (볼러스)</td></tr>
  <tr><td>3: basal (기저)</td></tr>
  <tr><td>4: Change the infusion set (주입 세트 교체)</td></tr>

  <!-- Group 2: one screenshot containing 2 buttons -->
  <tr>
    <td rowspan="3"><img src="../images/AP550/page-2.jpg" alt="버튼"></td>
    <td>1: Settings (설정)</td>
  </tr>
  <tr><td>2: History (이력)</td></tr>
  <tr><td>3: Device Info (장치 정보)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3.jpg" alt="기저 메뉴"></td>
    <td>1: Normal Basal Rate (일반 기저 주입량)</td>
  </tr>
  <tr><td>2: Temporary Basal Rate (임시 기저 주입량)</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-3-2.jpg" alt="버튼"></td>
    <td>1: 임시 기저 주입량을 퍼센트로 설정합니다.</td>
  </tr>
  <tr><td>2: 임시 기저 주입량을 주입 속도(U/h)로 설정합니다</td></tr>

  <tr>
    <td rowspan="2"><img src="../images/AP550/page-1-2.jpg" alt="버튼"></td>
    <td>1: Manual Bolus (수동 볼러스)</td>
  </tr>
  <tr><td>2: Preset Bolus (미리 설정한 볼러스)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1.jpg" alt="버튼"></td>
    <td>1: Alarm (알람)</td>
  </tr>
  <tr><td>2: Time (시간)</td></tr>
  <tr><td>3: Infusion (주입)</td></tr>
  <tr><td>4: Wireless (무선)</td></tr>

  <tr>
    <td rowspan="4"><img src="../images/AP550/page-2-1-3.jpg" alt="버튼"></td>
    <td>1: Bolus Settings (볼러스 설정)</td>
  </tr>
  <tr><td>2: Low Reservoir Threshold (레저버 부족 기준값)</td></tr>
  <tr><td>3: Max basal (최대 기저)</td></tr>
  <tr><td>4: Max bolus (최대 볼러스)</td></tr>

</table>

### 레저버와 주입 세트 교체

주입 경로를 열어야 할 때는 언제나 메인 메뉴의 **Change the infusion set**(주입 세트 교체) 버튼을 사용합니다. 두 가지 경우가 있습니다:

* 레저버의 인슐린을 다 써서 레저버를 새것으로 바꿔야 할 때:

  ![AP550 레저버 교체, 1~3단계](../images/AP550/rewind_change_reservoir_1.jpg)

  ![AP550 레저버 교체, 4~6단계](../images/AP550/rewind_change_reservoir_2.jpg)

  ![AP550 레저버 교체, 7~9단계](../images/AP550/rewind_change_reservoir_3.jpg)

  ![AP550 레저버 교체, 10~12단계](../images/AP550/rewind_change_reservoir_4.jpg)

  ![AP550 레저버 교체, 13단계와 14단계](../images/AP550/rewind_change_reservoir_5.jpg)

* 주입 세트(튜브와 캐뉼라)를 바꿔야 할 때:

  ![AP550 프라이밍만, 1~3단계](../images/AP550/prime_only_1.jpg)

  ![AP550 프라이밍만, 4~6단계](../images/AP550/prime_only_2.jpg)

  ![AP550 프라이밍만, 7~9단계](../images/AP550/prime_only_3.jpg)

  ![AP550 프라이밍만, 10~12단계](../images/AP550/prime_only_4.jpg)


### 펌프 알람

확인이 필요한 일이 생기면 펌프에 알람 화면이 표시됩니다. 아래 사진은 펌프에 표시되는 알람과 누를 수 있는 버튼을 보여 줍니다. 각 알람의 설명은 표에 있습니다.


<table>
  <tr>
    <th>Alarm</th>
    <th>의미 / 해야 할 일</th>
  </tr>
  <tr>
    <td rowspan="9"><img src="../images/AP550/alarm.jpg" alt="펌프 알람"></td>
    <td><strong>H1 Pump battery empty</strong>(펌프 건전지 방전) — AAA 건전지가 다 닳았습니다. 즉시 교체하십시오.</td>
  </tr>
  <tr><td><strong>H2 Abnormal pump motor</strong>(펌프 모터 이상) — 펌프가 모터 고장을 감지했습니다. 펌프 사용을 멈추고 공급업체에 연락하십시오.</td></tr>
  <tr><td><strong>H3 Insulin depleted</strong>(인슐린 소진) — 인슐린이 다 떨어졌습니다. 주입을 끝낼 수 없습니다.</td></tr>
  <tr><td><strong>H4 Occlusion</strong>(막힘) — 튜브나 캐뉼라가 막혔습니다. 주입 세트를 확인하고 필요하면 교체하십시오.</td></tr>
  <tr><td><strong>L1 Reservoir empty</strong>(레저버 없음) — 레저버가 감지되지 않습니다.</td></tr>
  <tr><td><strong>L2 Pipeline detachment</strong>(튜브 분리) — 튜브가 빠졌습니다. 주입 세트를 다시 연결하거나 교체하십시오.</td></tr>
  <tr><td><strong>L3 Low battery</strong>(건전지 부족) — 건전지가 거의 다 닳았습니다. 곧 교체하십시오.</td></tr>
  <tr><td><strong>L4 Insufficient insulin</strong>(인슐린 부족) — 남은 인슐린이 알람 기준값보다 적습니다.</td></tr>
</table>

### 펌프 안내 메시지

펌프는 알람 외에도 **안내 메시지**를 표시합니다. 이것은 동작을 확인하도록 요청하거나 펌프 상태를 알려 주는 짧은 화면입니다. 아래 표는 각 안내 메시지 화면과 그 의미를 보여 줍니다.


<table>
  <tr>
    <th>안내 메시지</th><th>의미</th>
    <th>안내 메시지</th><th>의미</th>
    <th>안내 메시지</th><th>의미</th>
  </tr>

  <!-- Row 1: prompts 1–3 -->
  <tr>
    <td><img src="../images/AP550/prompt-01.jpg" width="140" alt="안내 메시지 1"></td>
    <td>기기의 전원이 너무 오래 꺼져 있었습니다. 시간을 다시 설정하십시오.</td>
    <td><img src="../images/AP550/prompt-02.jpg" width="140" alt="안내 메시지 2"></td>
    <td>값이 최댓값을 넘습니다. 다시 입력하십시오.</td>
    <td><img src="../images/AP550/prompt-03.jpg" width="140" alt="안내 메시지 3"></td>
    <td>** 분 전에 ** U를 주입했습니다.</td>
  </tr>

  <!-- Row 2: prompts 4–6 -->
  <tr>
    <td><img src="../images/AP550/prompt-04.jpg" width="140" alt="안내 메시지 4"></td>
    <td>이 볼러스는 최대 ** U까지 주입할 수 있습니다.</td>
    <td><img src="../images/AP550/prompt-05.jpg" width="140" alt="안내 메시지 5"></td>
    <td>4시간 볼러스 한도에 도달했습니다: ** U.</td>
    <td><img src="../images/AP550/prompt-06.jpg" width="140" alt="안내 메시지 6"></td>
    <td>하루 볼러스 한도에 도달했습니다: ** U.</td>
  </tr>

  <!-- Row 3: prompts 7–9 -->
  <tr>
    <td><img src="../images/AP550/prompt-07.jpg" width="140" alt="안내 메시지 7"></td>
    <td>볼러스가 중단되었습니다. 기록을 확인하십시오.</td>
    <td><img src="../images/AP550/prompt-08.jpg" width="140" alt="안내 메시지 8"></td>
    <td>현재 알람 상태에서는 주입을 재개할 수 없습니다.</td>
    <td><img src="../images/AP550/prompt-09.jpg" width="140" alt="안내 메시지 9"></td>
    <td>볼러스 주입 중입니다. 주입 세트를 교체할 수 없습니다.</td>
  </tr>

  <!-- Row 4: prompts 10–12 -->
  <tr>
    <td><img src="../images/AP550/prompt-10.jpg" width="140" alt="안내 메시지 10"></td>
    <td>임시 기저 주입 중입니다. 주입 세트를 교체할 수 없습니다.</td>
    <td><img src="../images/AP550/prompt-11.jpg" width="140" alt="안내 메시지 11"></td>
    <td>볼러스 주입 중입니다. 편집할 수 없습니다.</td>
    <td><img src="../images/AP550/prompt-12.jpg" width="140" alt="안내 메시지 12"></td>
    <td>임시 기저 주입 중입니다. 편집할 수 없습니다.</td>
  </tr>

  <!-- Row 5: prompts 13–15 -->
  <tr>
    <td><img src="../images/AP550/prompt-13.jpg" width="140" alt="안내 메시지 13"></td>
    <td>용량이 0입니다. 설정할 수 없습니다.</td>
    <td><img src="../images/AP550/prompt-14.jpg" width="140" alt="안내 메시지 14"></td>
    <td>주입이 일시 정지되었습니다. 주입을 재개하려면 홈 화면으로 가십시오.</td>
    <td><img src="../images/AP550/prompt-15.jpg" width="140" alt="안내 메시지 15"></td>
    <td>모든 주입이 일시 정지되었습니다. 편집할 수 없습니다.</td>
  </tr>

  <!-- Row 6: prompts 16–18 -->
  <tr>
    <td><img src="../images/AP550/prompt-16.jpg" width="140" alt="안내 메시지 16"></td>
    <td>새 건전지가 아닙니다.</td>
    <td><img src="../images/AP550/prompt-17.jpg" width="140" alt="안내 메시지 17"></td>
    <td>건전지를 교체하십시오.</td>
    <td><img src="../images/AP550/prompt-18.jpg" width="140" alt="안내 메시지 18"></td>
    <td>시간을 다시 설정하십시오.</td>
  </tr>

  <!-- Row 7: prompts 19–21 -->
  <tr>
    <td><img src="../images/AP550/prompt-19.jpg" width="140" alt="안내 메시지 19"></td>
    <td>인슐린 펌프 설정값을 다시 설정하십시오.</td>
    <td><img src="../images/AP550/prompt-20.jpg" width="140" alt="안내 메시지 20"></td>
    <td>끝나지 않은 작업이 있습니다.</td>
  </tr>
</table>

## 개요 화면

AP550 개요 화면에는 펌프 상태가 표시됩니다:

* 맨 위의 연결 카드: 누르면 **연결** 또는 **연결 해제**합니다.
* 정보 행: 일련번호, 배터리, 마지막 연결, 하루 주입량, 레저버, 기본 기저 주입량, 기저 단위, 볼러스 단위, 펌웨어, 최대 볼러스, 최대 기저.
* **펌프 이력** — 볼러스, 임시 기저, 알람, 레저버 채우기 등. 이 이력은 펌프에서 직접 가져오며 휴대폰에만 저장됩니다.
* **펌프 주입 정지 / 펌프 주입 재개** — 펌프 주입을 멈추거나 다시 시작합니다. AAPS가 먼저 확인을 요청합니다.
* **연결 상태** — 지난 연결 및 연결 해제 이벤트 목록.
* **펌프 소리 켜기/끄기** — 펌프 소리를 끄거나 켭니다. AAPS가 먼저 확인을 요청합니다.

## 설정

구성 관리자에서 펌프 설정을 여십시오(AP550 옆의 톱니바퀴):

* **기저를 퍼센트로 표시** — 이 펌프는 퍼센트 임시 기저를 사용합니다 (10 % – 300 %). 이 설정을 켜면 AAPS는 임시 기저를 U/h 대신 퍼센트로 보내고 표시합니다.
* **저혈당 위험 경고** — 가까운 시간 안에 저혈당이 올 가능성이 높으면 펌프가 경고합니다. AAPS는 하루에 한 번, 그리고 볼러스를 할 때마다 위험을 확인합니다.
* **페어링 해제** — 펌프 정보를 지웁니다.

## 볼러스 한도

펌프와 드라이버는 줄 수 있는 인슐린 양을 제한합니다:

* 1회 최대 볼러스 — 펌프에서 설정합니다.
* **4시간 총 볼러스 한도** — 펌프 최대 볼러스의 2배.
* **하루 총 볼러스 한도** — 펌프 최대 볼러스의 4배.

AAPS는 이 한도 중 하나라도 넘게 되는 볼러스를 막습니다.

## 오류와 알람

### 인슐린 주입 중 오류

볼러스 주입 중에 연결이 끊어지면(예를 들어 휴대폰에서 멀어진 경우), AAPS는 펌프와 통신이 끊어졌다는 메시지를 표시하고 **실제로 주입된 볼러스 양을 펌프에서 확인하도록** 요청합니다. 실제 양은 다음 연결 때 펌프에서 읽어 옵니다.

### 주입 오류 코드

주입에 실패하면 펌프가 코드를 보고합니다. 가장 중요한 코드는 다음과 같습니다:

| 코드 | 의미                                     |
| -- | -------------------------------------- |
| 01 | 수동으로 주입을 일시 정지함                        |
| 03 | 펌프 모터 이상                               |
| 04 | 펌프 건전지 방전                              |
| 05 | 하루 용량 한도에 도달함                          |
| 06 | 막힘(펌프 튜브 막힘)                           |
| 07 | 레저버 비어 있음                              |
| 08 | 튜브 분리                                  |
| 09 | 볼러스가 펌프 최댓값을 넘음                        |
| 10 | 건전지 부족 — 또는 펌프에서 이미 볼러스 / 임시 기저가 진행 중임 |
| 12 | 통신 오류, 펌프를 다시 연결하십시오                   |

### 연결 문제

AAPS가 펌프에 연결하려고 하는 동안 몇 분마다 다음을 알려 줍니다:

1. 펌프가 검색 가능한 거리 안에 있는지 확인하십시오.
2. 펌프와 휴대폰의 블루투스가 켜져 있는지 확인하십시오.

AAPS가 10분 넘게 혈당 데이터를 받지 못하면 알림("AAPS 혈당 데이터 끊김")을 표시하므로 연결을 확인할 수 있습니다.

### 기저 프로파일 불일치

펌프의 기저 프로파일이 AAPS의 프로파일과 맞지 않으면, 펌프는 자체 주입량을 보고합니다(예: "펌프 기저 주입량: 0.80 U/h, 프로파일을 다시 설정하십시오"). AAPS에서 프로파일을 다시 보내십시오.

## 페어링 해제와 휴대폰 교체

* **페어링 해제** — 펌프 설정에서 "페어링 해제"를 누르고 확인하십시오. 드라이버가 펌프 주소와 일련번호를 지웁니다. 펌프는 Android 블루투스 설정에는 계속 페어링된 상태로 남습니다. 원하면 그곳에서도 삭제할 수 있습니다.
* **다른 펌프 페어링** — 페어링 마법사를 다시 시작하기만 하면 됩니다. 새 펌프를 페어링하면 이전 등록을 대신하며, 이전 펌프의 이력은 합쳐지지 않습니다.
* **휴대폰 교체** — 이전 휴대폰에서 페어링을 해제한 다음(또는 그냥 다시 페어링), 이전 휴대폰에서 [설정 내보내기](../Maintenance/ExportImportSettings.md)를 하고, 새 휴대폰에 AAPS를 설치한 다음 [설정 가져오기](../Maintenance/ExportImportSettings.md)를 하십시오. 연결이 돌아오지 않으면 [위에서](#AP550-Insulin-Pump-pairing-pump) 설명한 대로 펌프를 다시 페어링하십시오.

## AP550 사용 중 시간대 이동

AP550은 24시간이 넘는 시간 변경을 지원하지 않습니다. 여러 시간대를 이동하면, 휴대폰 시간이 바뀐 후 다음 연결 때 AAPS가 펌프 시간을 업데이트합니다. 차이가 24시간을 넘으면 AAPS는 먼저 휴대폰과 펌프의 시간을 확인하도록 요청합니다.

펌프의 시간이 바뀌면 펌프 이력에 잘못된 기저 기록이 생길 수 있다는 점에 유의하십시오. [펌프 사용 중 시간대 이동](#timezone-traveling-with-pumps)도 참조하십시오.