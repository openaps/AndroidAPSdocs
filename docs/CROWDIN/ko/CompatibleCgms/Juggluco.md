# Juggluco 설정

Juggluco는 BYODA, xDrip 등을 대신할 수 있는 앱입니다. 블루투스로 센서의 **혈당** 데이터를 읽으며, 이 데이터는 **AAPS**로 전송됩니다.

Juggluco는 다음 센서와 함께 사용할 수 있습니다:

- FreeStyle Libre: 2, 2+, 3 및 3+
- Dexcom: G7 및 ONE+
- Accu-Chek: SmartGuide
- CareSens: Air
- Sibionics: GS1Sb, GS2 및 GS3
- Linx / Lumiflex / Aidex X

Dexcom G6, 기존 Dexcom ONE 및 Medtronic 센서는 Juggluco의 호환 목록에 없습니다.

아직 설정하지 않았다면 [Juggluco](https://www.juggluco.nl/Juggluco/download.html)를 다운로드하십시오.

[안내](https://www.juggluco.nl/Jugglucohelp/introhelp.html)에 따라 센서를 Juggluco에 연결하십시오.

Juggluco를 **AAPS**와 연결하는 방법은 2가지입니다

1. Juggluco > **AAPS** - Juggluco에서 xDrip broadcast를 켜십시오. 이 기능의 이름과 달리, 이 설정은 **혈당** 데이터를 xDrip+ 앱이 아니라 **AAPS**로 보냅니다
2. Juggluco > xDrip > **AAPS** - ‘patched libre’를 켜십시오(G7 같은 다른 센서에도 사용할 수 있습니다). 이 기능의 장점은 Libre 센서를 사용할 때 1분 측정값을 평균하고 평활화하여 5분 측정값으로 만든다는 것입니다.

## 모든 CGM 시스템에 공통인 기본 설정

### Nightscout 업로더 끄기

다른 앱이 **혈당** 데이터(혈당 및 처치)를 Nightscout에 업로드하지 않게 하십시오.

데이터가 중복되지 않도록 Juggluco에서 Nightscout로 업로드하는 기능을 모두 끄십시오.

![Nightscout 업로드 끄기](../images/juggluco/DisableNightscoutUpload.png)

(juggluco-to-aaps)=

## Juggluco에서 AAPS로

Juggluco는 **혈당** 데이터를 **AAPS**로 직접 보낼 수 있습니다. [신뢰할 수 있는 센서](#GettingStarted-TrustedBGSource)를 사용하고 폐쇄 루프를 사용하려는 경우, **AAPS**에서 **SMB**를 항상 사용할 수 있습니다.

Libre 2/2+/3/3+ 센서를 사용할 때는 1분마다의 측정값이 **AAPS**로 전송되지만, **AAPS**가 1분마다 계산하지는 않습니다.

Juggluco에서 xDrip broadcast를 켜고(Patched Libre는 켜지 마십시오), **AAPS** 패키지 정보를 확인하고 저장하십시오. **AAPS**의 ‘구성’에서 xDrip **혈당** 데이터 소스를 선택하십시오.

**AAPS**에서 **AAPS의** ‘구성’을 열고 충분한 [평활화](./SmoothingBloodGlucoseData.md)를 적용하십시오.

![Juggluco에서 AAPS로](../images/juggluco/Juggluco-AAPS.png)

(juggluco-to-xdrip)=

## Juggluco에서 xDrip으로

Juggluco는 **혈당** 데이터를 **xDrip**으로 보낼 수 있으며, xDrip이 이 데이터를 **AAPS**로 보냅니다.

Juggluco에서 Patched Libre를 켜고(xDrip broadcast는 켜지 마십시오), dexdrip 패키지 정보를 확인하고 저장하십시오. **AAPS**에서 xDrip 혈당 데이터 소스를 선택하십시오.

필요하면 **AAPS**에서 충분한 [평활화](./SmoothingBloodGlucoseData.md)를 적용하십시오. Libre 2/2+/3/3+ 센서를 사용할 때 xDrip은 1분마다의 측정값을 평균하고 평활화하여 5분 측정값으로 만듭니다. [여기를 참조하십시오](#libre2-value-smoothing-raw-values).

![Juggluco에서 xDrip으로](../images/juggluco/Juggluco-xDrip+.png)
