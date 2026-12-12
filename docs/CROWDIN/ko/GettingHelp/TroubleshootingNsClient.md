(Troubleshooting-NSClient-troubleshooting-nsclient)=

# NSClient 문제 해결

NSClient는 Nightscout와의 안정적인 통신이 필요합니다. 연결이 불안정하면 동기화 오류가 생기고 데이터 사용량이 많아집니다.

Nightscout에서 아무도 사용자를 팔로우하지 않는다면 배터리를 아끼기 위해 NSClient를 일시 중지할 수 있습니다. 또는 Wi-Fi 연결 중이거나 충전 중일 때만 연결되도록 NSClient를 설정할 수 있습니다.

* 불안정한 연결은 어떻게 알 수 있습니까?

NSClient 화면(**구성** > **통신** > **NSClientV3** > **플러그인 열기**)을 열고 **상태**와 로그를 확인하십시오. While a websocket is used (always on **AAPSClient**; on the main phone while **Allow client control** is on or Nightscout is the BG source), the status should stay "connected", with almost no reconnection messages in the log. Without a websocket the main phone checks Nightscout every 5 minutes. 재연결이 많이 보이면 문제가 있는 것입니다.

* 재시작

먼저 Nightscout를 재시작한 다음 휴대폰을 재시작하여 문제가 계속되는지 확인하십시오.

Nightscout가 Heroku에 호스팅되어 있다면 다음과 같이 Nightscout를 재시작할 수 있습니다: Heroku에 로그인하고, Nightscout 앱 이름을 클릭하고, 'More' 메뉴를 클릭한 다음 'Restart all dynos'를 클릭하십시오.

다른 호스팅 서비스를 사용한다면 해당 서비스의 안내 문서를 따르십시오.

* 휴대폰 문제

Android가 휴대폰을 절전 모드로 전환할 수 있습니다. 휴대폰의 전원 옵션에서 AAPS가 예외로 설정되어 있어 항상 백그라운드에서 실행될 수 있는지 확인하십시오.

네트워크 신호가 강한 곳에서 NSClient를 다시 확인하십시오.

다른 휴대폰으로 시도해 보십시오.

* Nightscout

사이트가 Azure에 호스팅되어 있다면, Heroku로 옮긴 후 연결 문제가 나아졌다는 사용자가 많습니다.

Azure에서 연결 문제를 피하는 방법은 Application settings에서 HTTP protocol을 2.0으로, Websockets를 ON으로 설정하는 것입니다

    {admonition} 원격 제어에는 웹소켓이 필요합니다
    :class: important
    **AAPSClient**에서 원격 제어를 하려면 두 휴대폰 모두에서 웹소켓이 **반드시** 필요합니다. The main phone uses one only while **Allow client control** is on. 웹소켓 연결이 계속 끊기면 원격 제어가 작동하지 않습니다. 데이터 동기화는 계속 작동하지만 더 느려집니다. Nightscout 호스트가 웹소켓을 지원해야 합니다.

* Nightscout에서 혈당 측정값을 받지 못함

If **AAPS** connects to Nightscout correctly but BG displays as N/A: check that **NSClient BG** is selected in **Configuration** → **BG Source**. **AAPS** takes BG from Nightscout only then.

(troubleshooting-nsclient-full-sync-nothing)=

* Full sync loads nothing, or only food

**Full sync** takes only the data that an **AAPS** master wrote to Nightscout (see [What the master takes from Nightscout](#client-master-control-hardened-mode)). If it finds no such data, the NSClient log says "*No records of an AAPS master found, only food is taken*". This happens when your data was written by other apps, or through the old Nightscout API v1. To take everything that is in Nightscout, put an empty file named `full_sync_all` (no file extension) in the `extra` subfolder of your AAPS directory (usually `AAPS/extra`) and start **Full sync** again. **AAPS** uses the file for this one Full sync and then deletes it.

* 그래도 오류가 계속 발생한다면...

MongoDB에서 (또는 Nightscout의 database size 플러그인으로) 데이터베이스 크기를 확인하십시오. MongoDB의 무료 요금제를 사용한다면 496MB는 데이터베이스가 가득 찼다는 뜻이며 정리가 필요합니다. [데이터베이스 크기를 확인하고 데이터를 정리하려면 이 Nightscout 안내를 따르십시오](https://nightscout.github.io/troubleshoot/troubleshoot/#database-full).

데이터베이스에서 데이터를 지우기 전에, 아직 설정하지 않았다면 AAPS 데이터를 Open Humans 프로젝트에 기부하는 것을 고려하십시오 (연구용). 방법은 [OpenHumans 설정 페이지](../SupportingAaps/OpenHumans.md)에 있습니다.