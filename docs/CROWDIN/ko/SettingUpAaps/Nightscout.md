# Nightscout

(Nightscout-security-considerations)=

## 보안상의 고려 사항

Nightscout는 **AAPS**의 리포팅 및 모니터링 서버입니다. **AAPS**가 데이터를 Nightscout에 업로드하면, 사용자나 보호자가 Nightscout 웹사이트나 팔로워 앱에서 데이터를 봅니다. Nightscout에는 의료 데이터, 프로파일, 처치가 저장되므로 Nightscout 웹사이트의 보안을 생각해 두는 것이 좋습니다.

**AAPS** 4에서는 원격 제어가 Nightscout 웹사이트를 거치지 않습니다. Treatments or targets typed directly into Nightscout are **not applied** by **AAPS** (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). 원격 명령은 대신 페어링된 **AAPSClient**에서 옵니다. [마스터 ↔ 클라이언트 제어](#client-master-control)를 참조하십시오.

Nightscout를 AAPS의 혈당 데이터 소스로 사용한다면 최대한 주의하십시오.

### Nightscout settings

[인증 역할](https://nightscout.github.io/nightscout/security)을 사용하면 Nightscout 사이트에 대한 공개 접근을 막을 수 있습니다. URL은 반드시 `readable` 토큰과 함께만 공유하고, `admin` 토큰과 함께 공유하지 마십시오.

Nightscout `API_SECRET`은 사이트의 주 비밀번호입니다. 공개적으로 공유하지 마십시오.

(Nightscout-aaps-settings)=

### AAPS 설정

From **AAPS** 4.0.2 there are no settings for what **AAPS** sends to Nightscout or takes from it:

* **AAPS** uploads all its data to Nightscout, BG included. If Nightscout is your BG source, the BG is not uploaded again.
* **AAPS** takes from Nightscout only BG (when Nightscout is your BG source), the food list, and the data of a **Full sync** (only what an **AAPS** master wrote). Profile changes, treatments and temp targets entered in Nightscout are not used.

See [What the master takes from Nightscout](#client-master-control-hardened-mode) for the details.

### 추가 보안 설정

[안전 우선](#preparing-safety-first)에 설명된 대로 휴대폰을 최신 상태로 유지하십시오.

(Nightscout-manual-nightscout-setup)=

## Nightscout 수동 설정

이미 Nightscout 사이트가 있다고 가정합니다. 없다면 설정 방법 전체는 [Nightscout](http://nightscout.github.io/nightscout/new_user/) 페이지를 참조하십시오. 아래 안내는 Nightscout 사이트에도 추가해야 하는 설정입니다. Your Nightscout site needs to be at least version 15.0.9 (for **AAPS** 4.0.2 and newer), so please check you are running the [latest version](https://nightscout.github.io/update/update/#updating-your-site-to-the-latest-version) otherwise you will get an error message on your AAPS app.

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