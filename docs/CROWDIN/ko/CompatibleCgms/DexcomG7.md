# Dexcom G7, ONE+ 및 Stelo


## 미리 알아야 할 기본 사항

G6와 달리 G7, ONE+ 및 Stelo 시스템은 앱에서도, 리더기에서도 값을 평활화하지 않는다는 점에 주의하십시오. 자세한 내용은 [여기](https://www.dexcom.com/en-us/faqs/why-does-past-cgm-data-look-different-from-past-data-on-receiver-and-follow-app)에서 볼 수 있습니다.

```{admonition} Smoothing method 
Dexcom G7/ONE+/Stelo에 권장하는 방법은 [평활화 방법](../CompatibleCgms/SmoothingBloodGlucoseData.md)을 읽어 보십시오.
```

## 1. xDrip(G7, ONE+ 또는 Stelo에 직접 연결)

- xDrip이 센서에 직접 연결합니다: 센서에는 앱 하나만 연결할 수 있으므로 Dexcom 앱을 삭제하십시오. Dexcom 앱을 계속 사용하려면 대신 [xDrip 동반 앱(Companion App)](#DexcomG7-xdrip-companion-app)을 사용하십시오.
- 여기의 안내를 따르십시오: [xDrip G7, ONE+ 및 Stelo](https://navid200.github.io/xDrip/docs/Dexcom/G7.html). 최신 xDrip 버전이 필요합니다. 최소 버전은 링크된 페이지를 확인하십시오.
- [**구성 → 혈당 출처**](#Config-Builder-bg-source)에서 xDrip을 선택하십시오.

- xDrip 설정 페이지 [xDrip 설정](../CompatibleCgms/xDrip.md)의 설명에 따라 xDrip 설정을 조정하십시오.

## 2. Build Your Own Dexcom App(G7만 해당)

```{admonition} Old app version
:class: warning
Dexcom BYODA는 이제 매우 오래된 버전의 앱이며 업데이트할 수 없습니다. ONE+와 Stelo에서는 사용할 수 없습니다.
```

-   [Build Your Own Dexcom App](https://docs.google.com/forms/d/e/1FAIpQLScD76G0Y-BlL4tZljaFkjlwuqhT83QlFM5v6ZEfO7gCU98iJQ/viewform?fbzx=2196386787609383750)(BYODA)은 AAPS로의 로컬 브로드캐스트를 지원합니다

-   이 앱을 사용하면 어떤 Android 스마트폰에서든 Dexcom G7을 사용할 수 있습니다.
-   원래 Dexcom 앱을 삭제하십시오
-   다운로드한 apk를 설치하십시오.
-   패치된 앱에 센서 코드를 입력하십시오
-   잠시 후 BYODA가 센서 신호를 받기 시작합니다.

(DexcomG7-xdrip-companion-app)=

## 3. xDrip 동반 앱(Companion App)(G7, ONE+ 및 Stelo)

공식 Dexcom 앱이 계속 센서에 연결되어 있습니다. xDrip은 Dexcom 앱의 알림에서 혈당값을 읽어 **AAPS**로 보냅니다.

```{admonition} Not a trusted data source
:class: note
**AAPS**는 동반 앱(Companion App) 모드의 xDrip을 [신뢰할 수 있는 혈당 데이터 소스](#GettingStarted-TrustedBGSource)로 보지 않습니다: SMB가 항상 허용되지는 않습니다.

xDrip 없이 Dexcom 앱의 알림을 신뢰할 수 있는 데이터 소스로 읽으려면 [알림 읽기](#DexcomG7-notification-reader)를 사용하십시오.
```

### Dexcom 앱 알림 읽기

- Dexcom 앱을 설치된 상태로 두고 센서에 연결해 두십시오. Dexcom 앱의 알림은 계속 보여야 합니다: 알림을 무음으로 하거나 숨기지 마십시오.
- [xDrip](https://github.com/NightscoutFoundation/xDrip)을 다운로드하여 설치하십시오. xDrip에서 Dexcom 앱과 같은 혈당 단위를 사용하십시오.
- xDrip에서 **Settings** > **Hardware Data Source**로 이동하여 **Companion App**을 선택하십시오.

  ![xDrip Hardware Data Source: Companion App](../images/xDrip_Companion_DataSource.png)

- xDrip이 알림을 읽을 수 있는 권한을 요청합니다. **OK**를 누른 다음 목록에서 **xDrip**을 선택하고 **Allow notification access**(알림 액세스 허용)를 켜십시오.

  ![알림 액세스 목록](../images/xDrip_Companion_NotificationAccess1.png)

- **Allow notification access**(알림 액세스 허용)가 회색으로 표시되면(*Controlled by Restricted Setting*), xDrip이 Play 스토어에서 설치되지 않았기 때문에 Android가 이를 막고 있는 것입니다:

  ![제한된 설정으로 제어되는 알림 액세스](../images/xDrip_Companion_Restricted.png)

  xDrip 앱 정보를 여십시오(xDrip 아이콘을 길게 누름 > **App info**(앱 정보)). 오른쪽 위의 점 세 개 메뉴를 누르고 **Allow restricted settings**(제한된 설정 허용)를 선택하십시오. 그런 다음 알림 액세스 화면으로 돌아가서 허용하십시오.

  ![앱 정보: 제한된 설정 허용](../images/xDrip_Companion_AllowRestricted.png)

  ![xDrip에 알림 액세스가 허용됨](../images/xDrip_Companion_NotificationAccess2.png)

- Dexcom 앱에 새 값이 표시되면 xDrip에 측정값이 나타납니다. 아무것도 나타나지 않으면 xDrip에서 센서를 시작해야 할 수도 있습니다: 이것은 실제 센서에는 아무 영향이 없습니다. 이 모드에서 Stelo는 15분마다 측정값을 보냅니다.

### Companion Bluetooth(G7)

Dexcom 앱이 G7 센서에 연결되어 있으면, xDrip은 센서가 블루투스로 Dexcom 앱에 보내는 측정값도 함께 수신할 수 있습니다. xDrip은 센서와 페어링하지 않으며 센서 코드를 입력할 필요도 없습니다: Dexcom 앱이 계속 제어합니다.

**Companion Bluetooth**를 사용하면 xDrip은 알림이 나타난 시간 대신 센서에서 각 측정값의 정확한 시간과 추세를 받으며, 휴대폰이 범위 밖에 있던 동안의 빈 부분도 채웁니다(백필).

- xDrip에서 **Settings** > **Less common settings** > **Bluetooth Settings**로 이동하여 **Companion Bluetooth**를 켜십시오.

  ![xDrip Bluetooth Settings: Companion Bluetooth](../images/xDrip_Companion_Bluetooth.png)

- 이 기능은 모든 휴대폰과 Android 버전에서 작동하지는 않습니다. 문제가 보이면 이 기능을 끄십시오.
- 오래된 Dexcom 센서가 아직 휴대폰의 블루투스 목록에 있으면 xDrip이 잘못된 센서를 수신할 수 있습니다: Android **Settings**(설정) > **Connected devices**(연결된 기기)에서 더 이상 사용하지 않는 센서를 삭제하십시오.
- Companion Bluetooth는 G7용입니다. ONE+와 Stelo에서는 알림을 사용하십시오.

### AAPS 설정

- [**구성 → 혈당 출처**](#Config-Builder-bg-source)에서 xDrip을 선택하십시오.
- xDrip 설정 페이지 [xDrip 설정](../CompatibleCgms/xDrip.md)의 설명에 따라 xDrip 설정을 조정하십시오.

## 4. Juggluco(G7 및 ONE+)

버전 9.0 이상 필요

- 이전에 센서에 연결되어 있던 앱을 비활성화하십시오: 앱을 삭제하거나 "강제 중지"를 사용하십시오. 앱 설정에서 "근처 기기" 권한을 끄십시오. 앱의 배터리 사용을 제한하십시오.

- 블루투스 설정에서 센서를 삭제하십시오: Android 설정의 연결된 기기 목록에서 센서를 찾아 "삭제"를 선택하십시오. Dexcom G7 센서 이름은 DXCM으로 시작합니다.

- 다른 센서의 간섭을 피하십시오: 오래된 Dexcom 센서는 블루투스 범위 밖에 두십시오.

- G7 센서를 Juggluco에 연결하십시오: Juggluco 열기 → 왼쪽 메뉴 → Photo. G7 센서 어플리케이터에 있는 데이터 매트릭스 코드를 스캔하십시오. Juggluco가 센서를 찾을 때까지 최대 5분 동안 기다리십시오.

- 페어링 조건: 센서를 Juggluco와 페어링하는 것에 동의하십시오. 페어링하는 동안 화면이 잠기지 않도록 하십시오. 페어링에 실패하면 5분 기다린 후 다시 시도하십시오.

- 예외: Wear OS 워치는 동의 버튼을 누르지 않아도 페어링할 수 있습니다.

(DexcomG7-notification-reader)=

## 5. 알림 읽기(G7, ONE+ 및 Stelo)

공식 Dexcom 앱이 계속 센서에 연결되어 있습니다. **AAPS**는 다른 앱을 거치지 않고 Dexcom 앱의 알림에서 혈당 값을 직접 읽습니다.

```{admonition} Trusted data source
:class: note
Dexcom G7, ONE+ 및 Stelo 앱의 측정값은 [신뢰할 수 있는 혈당 데이터 소스](#GettingStarted-TrustedBGSource)입니다: SMB를 항상 허용할 수 있습니다.
```

이 페이지의 다른 방법과 비교하면 알림 읽기에는 다음과 같은 제한이 있습니다:

- **No trend arrow from the app**: **AAPS** works out the trend itself from your readings of the last 4 to 15 minutes. Right after a gap, a reading has no trend arrow.
- **No backfill**: readings missed while the phone was off or out of range are lost.
- 각 측정값에는 센서가 실제로 측정한 정확한 시간이 아니라 알림이 나타난 시간이 붙습니다.
- 40 - 405 mg/dL(2.2 - 22.5 mmol/L) 사이의 값만 읽습니다. "LOW"와 "HIGH"는 읽지 않습니다.
- Stelo는 15분마다 측정값을 보냅니다.

### Dexcom 앱 설정

- Dexcom 앱을 설치된 상태로 두고 센서에 연결해 두십시오.
- Dexcom 앱의 알림에 현재 혈당 값이 표시되는지 확인하십시오. Dexcom 앱의 알림은 계속 보여야 합니다: 알림을 무음으로 하거나 숨기지 마십시오.
- Dexcom 앱에서 **AAPS**와 같은 혈당 단위(mg/dL 또는 mmol/L)를 사용하십시오. 그렇지 않으면 **AAPS**가 값을 읽을 수 없습니다.

### AAPS 설정

- [**구성 → 혈당 출처**](#Config-Builder-bg-source)에서 **알림 읽기**를 선택하고 전환을 확인하십시오.

  ![혈당 출처: 알림 읽기 선택됨](../images/NotificationReader_BgSource.png)

- 메인 화면으로 돌아오면 **AAPS**에 **권한 필요**가 표시됩니다. **알림 접근** 옆의 **허용**을 누르십시오.

  ![권한 필요: 알림 접근](../images/NotificationReader_Permissions.png)

- Android가 알림 액세스 목록을 엽니다(이름은 Android 버전에 따라 다릅니다. 예: *Notification read, reply & control*). **AAPS**를 선택하고 **Allow notification access**(알림 액세스 허용)를 켠 다음 **Allow**(허용)로 확인하십시오.

  ![Android가 AAPS에 알림 액세스를 허용할지 묻습니다](../images/NotificationReader_AllowDialog.png)

  Android는 **AAPS**가 모든 알림을 읽을 수 있다고 경고합니다. **AAPS**는 지원되는 CGM 앱의 알림만 읽고 다른 알림은 모두 무시합니다.

  ![AAPS에 알림 액세스가 허용됨](../images/NotificationReader_AccessOn.png)

- **Allow notification access**(알림 액세스 허용)가 회색으로 표시되면(*Controlled by Restricted Setting*), **AAPS**가 Play 스토어에서 설치되지 않았기 때문에 Android가 이를 막고 있는 것입니다. **AAPS** 앱 정보를 여십시오(**AAPS** 아이콘을 길게 누름 > **App info**(앱 정보)). 오른쪽 위의 점 세 개 메뉴를 누르고 **Allow restricted settings**(제한된 설정 허용)를 선택하십시오. 그런 다음 알림 액세스 화면으로 돌아가서 허용하십시오.
- Dexcom 앱에 새 값이 표시되면 **AAPS**에 측정값이 나타납니다.

```{warning}
Dexcom 앱 알림에 혈당 숫자가 두 개 이상 있거나 하나도 없으면 **AAPS**는 그 알림을 건너뜁니다.
```
