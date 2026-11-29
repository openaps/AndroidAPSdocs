(omnipod5)=
# Omnipod 5

이 안내는 **AAPS**에서 **Omnipod 5** Pod를 사용하는 방법입니다.

```{admonition} In development
:class: warning
Omnipod 5 드라이버는 개발 중입니다. 아직 출시된 **AAPS** 버전에 포함되지 않았으며 테스트 빌드에서만 실행됩니다. 이 페이지의 화면과 단계는 출시 전에 아직 바뀔 수 있습니다.
```

```{contents} Table of contents
:depth: 1
:local: true
```

(omnipod5-how-it-works)=
## AAPS가 Omnipod 5를 사용하는 방법

Omnipod 5 드라이버는 [Omnipod DASH 드라이버](../CompatiblePumps/OmnipodDASH.md)와 거의 같은 방식으로 작동합니다:

- **AAPS**는 휴대폰의 블루투스로 Pod에 연결합니다. RileyLink나 다른 브리지 장치는 필요하지 않습니다.
- **AAPS**는 명령 (예: 볼러스나 **TBR**)을 보내거나 Pod 상태를 읽을 때만 연결하고, 바로 연결을 끊습니다.
- **AAPS**는 Pod를 일반 펌프처럼 제어합니다: 기저 주입량, **TBR**, 볼러스, **SMB**를 설정합니다. Pod 자체의 자동 모드는 사용하지 않습니다.
- 용량과 한도는 DASH와 같습니다: 볼러스는 0.05 U 단위, 기저 주입량은 0.05 U/h 단위 (최소 0.05 U/h), **TBR**은 최대 30 U/h, 최대 12시간입니다.
- 확장 볼러스는 지원하지 않습니다.

DASH와의 주요 차이는 **개인 인증서**입니다. **AAPS**가 Omnipod 5 Pod와 페어링하려면 이 인증서가 필요합니다. 첫 Pod를 활성화하기 전에 GitHub 계정으로 로그인하여 한 번만 받으면 됩니다 ([Omnipod 5 인증서 받기](#omnipod5-certificate) 참조).

(omnipod5-requirements)=
## 요구 사항

- Omnipod 5 Pod.
- Bluetooth Low Energy를 지원하는 호환 Android 휴대폰 ([스마트폰](../Getting-Started/Phones.md) 참조).
- Omnipod 5 드라이버가 포함된 **AAPS** 빌드.
- 확인된 이메일 주소가 있고 만든 지 7일 이상 된 [GitHub 계정](#omnipod5-github-account).
- Pod를 처음 활성화할 때 휴대폰의 인터넷 연결.
- 평소처럼 **AAPS**에 연결된, 지원되는 [연속 혈당 측정기(CGM)](../Getting-Started/CompatiblesCgms.md).

### 가장 중요한 안전 유의사항

다음이 없으면 **AAPS**를 Pod에 처음 연결하지 마십시오:

1. 여분의 Pod (3개 이상).
2. 여분의 인슐린과 주사용 도구.
3. **AAPS**가 작동하지 않을 때를 대비한, 작동하는 Omnipod 5 컨트롤러 또는 앱.

### Pod는 AAPS와만 통신합니다

Pod를 활성화한 장치만 그 Pod를 제어할 수 있습니다. **AAPS**가 Pod를 활성화하면, 그 Pod에는 Omnipod 5 컨트롤러나 앱을 사용할 수 없습니다. 그래도 다음 Pod를 위한 예비용으로 컨트롤러나 앱을 보관하십시오.

### Pod는 AAPS 없이도 인슐린 주입을 계속합니다

활성화할 때 **AAPS**는 활성 [**프로파일**](../SettingUpAaps/YourAapsProfile.md)의 기저 주입량을 Pod에 입력합니다. **AAPS**가 설정한 **TBR**은 정해진 시간 동안만 실행됩니다. 휴대폰과 Pod의 연결이 끊어지면, **TBR**이 끝날 때 Pod는 이 기저 주입량으로 돌아갑니다.

### 프로파일 한도

DASH와 같은 한도가 적용됩니다:

- **AAPS** 프로파일은 정각에 시작하는 기저 주입량만 지원합니다. 09:30에 시작하는 주입량은 09:00이나 10:00으로 옮겨야 합니다.
- **프로파일**에서 0 U/h 기저 주입량은 지원하지 않습니다. 대신 0 **TBR**, **펌프 연결 해제** 또는 **루프 일시 중지**를 사용하십시오.

(omnipod5-select)=
## AAPS에서 Omnipod 5 선택하기

1. 메인 화면 왼쪽 위의 **메뉴** (☰)를 열고 **구성**을 선택하십시오.
2. **펌프**를 누르고 **Omnipod 5** (*"Omnipod 5용 펌프 통합."*)를 선택하십시오.
3. 이제 **Omnipod 5** 카드에 버튼 두 개가 표시됩니다:
   - **설정**은 [Omnipod 5 설정](#omnipod5-settings)을 엽니다.
   - **플러그인 열기**는 [Omnipod 5 펌프 화면](#omnipod5-pump-screen)을 엽니다.

![구성 > 펌프에서 선택된 Omnipod 5 플러그인](../images/v4/Pumps/omnipod5_enabled.png)

(omnipod5-pump-screen)=
## Omnipod 5 펌프 화면

**관리** > **펌프**로 열거나, **Omnipod 5** 카드의 **플러그인 열기**로 여십시오. 이 화면에서 Pod를 활성화하고 비활성화하며, Pod 상태를 새로고침하고 Pod 이력을 봅니다.

활성 Pod가 없으면 **Pod 상태** 항목에 **활성화된 Pod 없음**이 표시되고 **Pod 활성화** 버튼이 표시됩니다:

![활성 Pod가 없는 Omnipod 5 펌프 화면](../images/v4/Pumps/omnipod5_pump_screen.png)

활성 Pod가 있으면 화면에 Pod 정보와 **Pod 비활성화** 버튼이 표시됩니다:

![활성 Pod가 있는 Omnipod 5 펌프 화면](../images/v4/Pumps/omnipod5_pump_screen_active.png)

항목과 버튼은 DASH 펌프 화면과 같습니다: [항목](#omnipod-dash-tab)과 그 아래의 버튼 목록을 참조하십시오. 몇 가지 참고 사항:

- **주입 상태**는 엔지니어링 모드 빌드에서만 표시됩니다.
- **레저버**는 Pod에 남은 인슐린이 50 U보다 적어질 때까지 *50.00 U 이상 남음*으로 표시됩니다. 그 다음에는 정확한 양이 표시됩니다.
- Pod 결함 후에는 **PDM 알림** 항목에 Omnipod 5 앱이 보여 주었을 방식으로 결함이 표시됩니다. 예: *막힘 감지됨*, *Pod 인슐린 소진*, *Pod 만료됨*, *Pod 꺼짐* 또는 *Pod 오류*.
- Pod를 일시 중지하는 버튼은 없습니다. 잠시 인슐린 주입을 멈추려면 0 **TBR**을 설정하십시오.

오른쪽 위의 **설정** (톱니바퀴) 아이콘은 [Omnipod 5 설정](#omnipod5-settings)을 엽니다.

(omnipod5-certificate)=
## Omnipod 5 인증서 받기

**AAPS**가 Omnipod 5 Pod와 페어링하려면 개인 인증서가 필요합니다. GitHub으로 로그인하여 한 번만 받으면 됩니다. 그 후에는 인터넷 연결 없이도 새 Pod를 활성화할 수 있습니다.

이 단계를 직접 시작할 필요는 없습니다: **Pod 활성화**를 눌렀을 때 아직 인증서가 설치되어 있지 않으면, **AAPS**가 먼저 **인증서 가져오기** 화면을 엽니다.

(omnipod5-github-account)=
### GitHub 계정

**AAPS**를 빌드할 때 사용하는 GitHub 계정을 사용하십시오. 계정은 다음 조건을 충족해야 합니다:

- **확인된 이메일 주소**가 있어야 합니다: GitHub이 보낸 확인 링크를 눌렀어야 합니다.
- 만든 지 **7일 이상**이어야 합니다.

아직 GitHub 계정이 없다면 [AAPS 빌드](../SettingUpAaps/BuildingAaps.md)를 참조하십시오. Omnipod 5를 시작하려는 날보다 최소 1주일 전에 계정을 만드십시오.

### 단계

1. 휴대폰이 인터넷에 연결되어 있는지 확인하십시오. Omnipod 5 펌프 화면을 열고 **Pod 활성화**를 누르십시오.

   인터넷 연결이 없으면 **AAPS**가 *연결할 수 없습니다. Omnipod 5 인증서를 받으려면 인터넷 연결이 필요합니다.*라는 메시지를 표시합니다. 휴대폰을 인터넷에 연결하고 **다시 시도**를 누르십시오.

   ![인터넷 연결이 없을 때의 인증서 가져오기 화면](../images/v4/Pumps/omnipod5_certificate_no_internet.png)

2. **인증서 가져오기** 화면이 열리고 **Connect O5 to AAPS** 페이지를 불러옵니다. 내용을 읽고 **Sign in with GitHub** (GitHub으로 로그인)를 누르십시오.

   GitHub 로그인은 이 단계에서만 사용됩니다. **AAPS**는 이를 저장하지 않습니다.

   ![Connect O5 to AAPS 페이지](../images/v4/Pumps/omnipod5_certificate_github.png)

3. GitHub 로그인 페이지가 열립니다: *Sign in to GitHub to continue to OSAID Keymanager*. OSAID Keymanager는 인증서를 발급하는 서비스입니다. GitHub 사용자 이름 또는 이메일 주소와 비밀번호를 입력하고 **Sign in** (로그인)을 누르십시오.

   ![GitHub 로그인 페이지](../images/v4/Pumps/omnipod5_certificate_sign_in.png)

4. GitHub에서 2단계 인증을 사용한다면, 평소처럼 로그인을 확인하십시오. 예를 들어 GitHub Mobile 앱을 열고 휴대폰에 표시된 숫자를 입력하십시오.

   ![GitHub 2단계 인증 페이지](../images/v4/Pumps/omnipod5_certificate_2fa.png)

5. 잠시 동안 *You are being redirected to the authorized application*이 표시됩니다. 기다리십시오: 링크를 누를 필요는 없습니다.

   ![리디렉션 페이지](../images/v4/Pumps/omnipod5_certificate_redirect.png)

6. **AAPS**에 *Omnipod 5 인증서를 가져왔습니다*라는 메시지가 표시되고, 활성화 마법사가 **Pod 채우기** 단계에서 열립니다. [Pod 활성화](#omnipod5-activate-pod)의 2단계부터 계속하십시오.

GitHub이 제3자 애플리케이션 (*OSAID Keymanager*)에 *user:email* 범위로 계정 접근이 허가되었다는 이메일을 보냅니다. 이는 정상입니다: 이 서비스는 계정을 확인하기 위해 이메일 주소만 읽습니다.

![로그인 후 받은 GitHub 이메일](../images/v4/Pumps/omnipod5_certificate_github_email.png)

```{admonition} New phone or reinstall
:class: note
인증서는 휴대폰에 암호화되어 저장됩니다. 내보낸 설정에는 포함되지 않습니다. **AAPS**를 다시 설치한 후나 새 휴대폰에서는, 다음에 **Pod 활성화**를 누를 때 **AAPS**가 GitHub으로 다시 로그인하라고 요청합니다. 그때 휴대폰이 인터넷에 연결되어 있는지 확인하십시오.
```

(omnipod5-activate-pod)=
## Activate Pod

1. Omnipod 5 펌프 화면 (**관리** > **펌프**)을 열고 **Pod 활성화**를 누르십시오.

   처음에는 **AAPS**가 먼저 [인증서를 받으라고](#omnipod5-certificate) 요청합니다.

   **AAPS**에서 **프로파일**을 한 번도 활성화한 적이 없다면, 마법사는 먼저 **프로파일 필요** 단계를 보여 줍니다: 활성화할 때 적용할 프로파일을 선택하고 계속하십시오.

2. **Pod 채우기** 단계에서 새 Pod를 3일 동안 사용할 수 있는 충분한 인슐린으로 채우십시오. **최소 80 U**가 필요합니다. Pod에서 나는 두 번의 신호음을 들으십시오: 최소량인 80 U가 채워졌다는 뜻입니다. 두 번의 신호음 후에도 채우기용 주사기를 완전히 비우십시오. 아직 Pod의 바늘 캡을 제거하지 마십시오.

   ***참고:** Pod 프라임에 약 3-10 U가 사용됩니다. 3일 동안 필요한 인슐린 양을 계산할 때 이 점을 기억하십시오.*

   새 Pod를 휴대폰 가까이에 두고 **다음**을 누르십시오.

   ![Pod 채우기 단계](../images/v4/Pumps/omnipod5_wizard_fill_pod.png)

3. **AAPS**에서 인슐린을 두 가지 이상 사용하면 **인슐린 선택** 단계가 표시됩니다. **활성화 예정**은 **AAPS**가 사용할 인슐린을 보여 줍니다. Pod에 다른 인슐린을 채웠다면 **변경**을 누르고 그 인슐린을 선택하십시오. 활성화가 끝나면 **AAPS**가 이 인슐린으로 **프로파일 전환**을 적용합니다. **다음**을 누르십시오.

   ![인슐린 선택 단계](../images/v4/Pumps/omnipod5_wizard_select_insulin.png)

4. **Pod 초기화** 단계에서 **AAPS**는 새 Pod와 페어링하고 Pod를 프라임합니다. Pod가 스스로 프라임하는 동안 딸깍 소리에 이어 째깍거리는 소리가 여러 번 들립니다. 이 과정이 끝나면 **다음** 버튼이 나타납니다. **다음**을 누르십시오.

   ![페어링 중인 Pod 초기화 단계](../images/v4/Pumps/omnipod5_wizard_initialize_pod.png)    ![완료된 Pod 초기화 단계](../images/v4/Pumps/omnipod5_wizard_initialize_pod_done.png)

   *검색 실패* 또는 *Pod가 너무 많이 발견됨* 같은 오류가 표시되면 **재시도**를 누르십시오. *Pod가 너무 많이 발견됨*의 경우, 먼저 활성화를 기다리는 다른 Pod에서 멀리 떨어지십시오.

5. **AAPS**에서 펌프 위치 순환을 관리한다면 ([위치 순환](#Aapsscreens-site-rotation) 설정의 **펌프 위치 순환 관리**), **부위 위치** 단계가 표시됩니다. 몸 그림에서 Pod를 붙일 곳을 누르고 **다음**을 누르거나, **건너뛰기**를 누르십시오.

   ![부위 위치 단계](../images/v4/Pumps/omnipod5_wizard_site_location.png)

6. 주입 부위를 준비하십시오: 손을 씻고, 비누와 물이나 알코올 솜으로 피부를 닦고, 피부가 완전히 마를 때까지 기다리십시오.

   **Pod 부착** 단계에서 Pod의 바늘 캡을 제거하십시오. 캐뉼라나 다른 무엇이 Pod 밖으로 튀어나와 있으면 **멈추십시오**: **취소**를 누르고 새 Pod로 다시 시작하십시오. 모든 것이 정상으로 보이면 접착면의 보호지를 떼어 내고 선택한 위치에 Pod를 붙이십시오. **다음**을 누르십시오.

   ![Pod 부착 단계](../images/v4/Pumps/omnipod5_wizard_attach_pod.png)

7. 확인 대화 상자가 나타납니다: *확인을 누르면, 캐뉼라가 삽입될 것입니다.* **Pod가 몸에 붙어 있을 때만 확인을 누르십시오.**

   ![캐뉼라를 삽입하기 전의 확인](../images/v4/Pumps/omnipod5_wizard_attach_pod_confirm.png)

8. **캐뉼라 삽입** 단계에서 **AAPS**가 기저 일정을 설정하고 Pod가 캐뉼라를 삽입합니다. 최대 1-2분이 걸릴 수 있습니다. 캐뉼라가 삽입되면 **다음** 버튼이 나타납니다. **다음**을 누르십시오.

   ***참고:** 캐뉼라가 삽입되기 전에 Pod 근처의 피부를 집어 올리면 캐뉼라가 부드럽게 들어갑니다.*

   ![진행 중인 캐뉼라 삽입 단계](../images/v4/Pumps/omnipod5_wizard_insert_cannula.png)    ![완료된 캐뉼라 삽입 단계](../images/v4/Pumps/omnipod5_wizard_insert_cannula_done.png)

9. **Pod 활성화됨** 단계가 표시됩니다. 캐뉼라가 올바르게 삽입되었는지 확인하십시오. 그렇지 않다고 생각되면 Pod를 교체하십시오. **완료**를 누르십시오.

   ![Pod 활성화됨 단계](../images/v4/Pumps/omnipod5_wizard_pod_activated.png)

10. 이제 펌프 화면에 활성 Pod가 표시되며, **Pod 상태**는 *실행 중*입니다. **Pod 활성화** 대신 **Pod 비활성화**가 표시됩니다: 새 Pod를 활성화하려면 먼저 활성 Pod를 비활성화해야 합니다.

    ***참고:** Pod를 활성화할 때마다 설정을 내보내고, 그 파일을 휴대폰이 아닌 안전한 곳에 복사하십시오 ([설정 내보내기](../Maintenance/ExportImportSettings.md) 참조).*

Pod를 프라임한 후에 활성화가 멈췄다면, **Pod 활성화**를 누르면 **Pod 부착** 단계부터 계속합니다.

(omnipod5-daily-use)=
## 비활성화, 경고와 Pod 이력

이 기능들은 DASH와 같은 방식으로 작동합니다:

- [Pod 비활성화](#omnipod-dash-deactivate-pod), 그리고 Pod가 더 이상 응답하지 않을 때 [Pod 폐기하기](#omnipod-dash-discard-pod).
- **프로파일 전환** 후에 주입이 중지된 채로 있을 때 [인슐린 주입 재개](#omnipod-dash-resuming-insulin-delivery).
- 만료 경고와 레저버 부족 경고를 위한 [Pod 경고 음소거](#omnipod-dash-silencing-pod-alerts).
- 드라이버가 스스로 보내는 작은 *기저 보정* 볼러스를 포함한 [Pod 이력 보기](#omnipod-dash-view-pod-history).

Pod는 활성화 후 72시간이 지나면 만료됩니다 (**Pod 만료**). 그 후 8시간의 유예 기간 동안 인슐린 주입을 계속하고, 활성화 후 80시간인 **Pod 최종 종료**에 멈춥니다.

(omnipod5-settings)=
## Omnipod 5 설정

Omnipod 5 펌프 화면의 **설정** (톱니바퀴) 아이콘으로 열거나, **구성** > **펌프**의 **Omnipod 5** 카드에서 **설정**으로 여십시오.

설정은 DASH 설정과 같으며, 세 부분으로 되어 있습니다:

- [확인 신호음](#omnipod-dash-settings): 볼러스, 기저, **SMB**, **TBR**에 대한 Pod 신호음.
- **경고**: 만료 미리 알림, 만료 경고, 레저버 부족 경고. Pod가 활성 상태일 때 이를 바꾸면 **AAPS**가 새 경고 설정을 Pod에 보냅니다.
- **알림**: **TBR**, **SMB** 또는 볼러스가 주입되었는지 **AAPS**가 확실하지 않을 때와 주입이 중지되었을 때 소리를 낼지 정합니다.

**고급 설정** 부분은 없습니다: Omnipod 5에서는 블루투스 본딩을 이용할 수 없습니다.

(omnipod5-troubleshooting)=
## Troubleshooting

대부분의 문제는 DASH와 같습니다: [문제 해결](#omnipod-dash-troubleshooting)과 [블루투스 문제 해결](../GettingHelp/BluetoothTroubleshooting.md)을 참조하십시오. 다음 문제는 Omnipod 5에만 해당합니다.

### 인증서 문제

- *연결할 수 없습니다. Omnipod 5 인증서를 받으려면 인터넷 연결이 필요합니다.*: 휴대폰을 인터넷에 연결하고 **다시 시도**를 누르십시오.
- GitHub 로그인이 거부됨: GitHub 계정의 이메일 주소가 확인되었는지, 계정을 만든 지 7일 이상 되었는지 확인하십시오.
- *인증서 가져오기 오류* 또는 *인증서를 가져올 수 없습니다. 다시 시도하십시오.*: 펌프 화면으로 돌아가서 **Pod 활성화**를 다시 누르십시오.
- *이 기기의 WebView는 인증서 브리지를 지원하지 않습니다.*: Google Play 스토어에서 **Android System WebView**를 업데이트하고 다시 시도하십시오.

### 불확실한 명령

명령을 보내는 동안 휴대폰과 Pod의 연결이 끊어지면, **AAPS**는 명령이 실행되었는지 확실히 알 수 없습니다. 그러면 알림이 표시됩니다. 예: *SMB 볼러스(0.55 U)가 성공했는지 확인할 수 없습니다. Pod 상태를 새로 고쳐 이 명령의 성공 여부를 확인하십시오.*

Pod가 범위 안에 있을 때 Omnipod 5 펌프 화면에서 **새로고침**을 누르십시오. 불확실한 명령이 확인되거나 부정될 때까지 **AAPS**는 새 볼러스나 **TBR**을 보내지 않습니다 (*이전 용량을 Pod에서 확인할 수 없어 새 용량을 보내지 않았습니다.*).

### Pod 결함

Pod가 고장 나면 인슐린 주입을 멈추고 신호음을 냅니다. **AAPS**는 결함 코드가 있는 알림을 표시합니다. 펌프 화면의 **PDM 알림** 항목은 Omnipod 5 앱처럼 무슨 일이 있었는지 알려 줍니다. 예: *막힘 감지됨. 인슐린 주입이 중지되었습니다. 지금 Pod를 교체하십시오. 혈당을 확인하십시오.*

혈당을 확인한 다음, [Pod를 비활성화](#omnipod-dash-deactivate-pod)하고 새 Pod를 활성화하십시오. 고장 난 Pod는 다시 사용할 수 없습니다.

(omnipod5-help)=
## 도움을 받을 수 있는 곳

Omnipod 5 드라이버는 자원봉사자들이 만듭니다. 먼저 이 페이지와 [Omnipod DASH 페이지](../CompatiblePumps/OmnipodDASH.md)를 읽으십시오. 그 다음 **Discord**의 *#AAPS* 채널 ([초대 링크](https://discord.gg/4fQUWHZ4Mw))에서 질문하거나 [도움 받기](../GettingHelp/WhereCanIGetHelp.md)를 참조하십시오. [로그 파일](../GettingHelp/AccessingLogFiles.md)과 함께 [GitHub 이슈](https://github.com/nightscout/AndroidAPS/issues)에 버그를 보고하십시오.
