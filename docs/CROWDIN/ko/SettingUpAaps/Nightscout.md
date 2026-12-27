# Nightscout

(Nightscout-security-considerations)=

## 보안상의 고려 사항

Nightscout는 **AAPS**의 리포팅 및 모니터링 서버입니다. **AAPS**가 데이터를 Nightscout에 업로드하면, 사용자나 보호자가 Nightscout 웹사이트나 팔로워 앱에서 데이터를 봅니다. Nightscout에는 의료 데이터, 프로파일, 처치가 저장되므로 Nightscout 웹사이트의 보안을 생각해 두는 것이 좋습니다.

**AAPS** 4에서는 원격 제어가 Nightscout 웹사이트를 거치지 않습니다. Nightscout에 직접 입력한 처치나 목표는 **AAPS**에 **적용되지 않습니다**([마스터가 Nightscout에서 받는 것](#client-master-control-hardened-mode) 참조). 원격 명령은 대신 페어링된 **AAPSClient**에서 옵니다. [마스터 ↔ 클라이언트 제어](#client-master-control)를 참조하십시오.

Nightscout를 AAPS의 혈당 데이터 소스로 사용한다면 최대한 주의하십시오.

### Nightscout 설정

[인증 역할](https://nightscout.github.io/nightscout/security)을 사용하면 Nightscout 사이트에 대한 공개 접근을 막을 수 있습니다. URL은 반드시 `readable` 토큰과 함께만 공유하고, `admin` 토큰과 함께 공유하지 마십시오.

Nightscout `API_SECRET`은 사이트의 주 비밀번호입니다. 공개적으로 공유하지 마십시오.

(Nightscout-aaps-settings)=

### AAPS 설정

**AAPS** 4.0.2부터는 **AAPS**가 Nightscout로 보내는 것과 받는 것에 대한 설정이 없습니다:

* **AAPS**는 혈당을 포함한 모든 데이터를 Nightscout에 업로드합니다. Nightscout가 혈당 출처이면 혈당은 다시 업로드되지 않습니다.
* **AAPS**는 Nightscout에서 혈당(Nightscout가 혈당 출처일 때), 음식 목록, **전체 동기화**의 데이터(**AAPS** 마스터가 기록한 것만)만 받습니다. Nightscout에서 입력한 프로파일 변경, 처치, 임시 목표는 사용되지 않습니다.

자세한 내용은 [마스터가 Nightscout에서 받는 것](#client-master-control-hardened-mode)을 참조하십시오.

### 추가 보안 설정

[안전 우선](#preparing-safety-first)에 설명된 대로 휴대폰을 최신 상태로 유지하십시오.

(Nightscout-manual-nightscout-setup)=

## Nightscout 수동 설정

이미 Nightscout 사이트가 있다고 가정합니다. 없다면 설정 방법 전체는 [Nightscout](http://nightscout.github.io/nightscout/new_user/) 페이지를 참조하십시오. 아래 안내는 Nightscout 사이트에도 추가해야 하는 설정입니다. Nightscout 사이트는 버전 15.0.9 이상이어야 합니다(**AAPS** 4.0.2 이상의 경우). [최신 버전](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version)을 사용하고 있는지 확인하십시오. 그렇지 않으면 AAPS 앱에 오류 메시지가 표시됩니다.

* [변수 편집](https://nightscout.github.io/nightscout/setup_variables/#nightscout-configuration)

* 다음과 같이 변수를 추가하거나 편집하십시오:
  
  * `ENABLE` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  * `DEVICESTATUS_ADVANCED` = `true`
  * `SHOW_FORECAST` = `openaps`
  * `PUMP_FIELDS` = `reservoir battery clock` 
  * [펌프 모니터링](https://github.com/nightscout/cgm-remote-monitor#pump-pump-monitoring)을 위해 여러 알람을 설정할 수 있습니다. 특히 배터리 % 알람을 권장합니다: 
    * `PUMP_WARN_BATT_P` = `51`
    * `PUMP_URGENT_BATT_P` = `26` 

* 변경 사항을 저장하십시오. 이제 Nightscout 사이트에 필(pill)이 표시됩니다. `SHOW_PLUGINS`에 추가하면 기본으로 표시되게 할 수 있습니다.
  
  * `SHOW_PLUGINS` = `careportal boluscalc food bwp cage sage iage iob cob basal dbsize pushover pump openaps`
  
  ![Nightscout 필(pill)](../images/nightscout1.png)

## 유료 SaaS(Software as a Service)로 사용하는 Nightscout

변수는 업체의 웹 인터페이스에서 설정하십시오. 필요하면 업체 지원 서비스에 문의하십시오.