- - -
tocdepth: 1
- - -

# 문서 업데이트 및 변경 사항

## 2026년 10월

- [AAPS Builder로 브라우저 빌드](#aaps-builder): 빌드 워크플로 버전 8. 이제 AAPS 개발자들이 [nightscout/aaps-builder](https://github.com/nightscout/aaps-builder) 저장소에서 관리합니다. 설정이 한 단계 짧아졌습니다: [설정 페이지](#aaps-builder-setup)의 [1단계](#aaps-builder-step1)에서 비공개 저장소를 그 저장소의 복사본으로 만듭니다. 빌드 워크플로가 이미 들어 있으므로 더 이상 워크플로를 추가할 필요가 없습니다. 이제부터 빌드 단계는 자동으로 업데이트됩니다: 사용자의 저장소는 빌드할 때마다 AAPS 개발자들이 배포한 버전을 실행하며, 사용자가 바꿀 것은 없습니다 (자동 빌드는 여전히 없습니다). 빌드 자체는 바뀌지 않으며, 기존 저장소도 계속 작동합니다. 이 자동 업데이트를 받으려면 [AAPS 업데이트](#aaps-builder-updates)의 설명대로 `.github/workflows/build.yml`을 한 번 교체하십시오. `KEYSTORE_SET` secret은 그대로 둡니다. 선택 사항인 [Google Drive 단계](#aaps-builder-google-drive)가 이제 휴대폰이나 컴퓨터의 설정 페이지에서 바로 작동합니다: 준비 파일이 필요 없습니다 @psonnera
- [스마트워치와 AAPS](#watches-external-companion-apps): **Samsung Tizen** 섹션이 **외부 연동 앱**으로 바뀌고, **AAPS** 브로드캐스트를 읽는 앱(WatchDrip+, GlucoDataHandler, G-Watch)을 소개합니다. [WatchDrip+](#watches-xiaomi-amazfit) 0.5 이상은 xDrip+ 없이 **AAPS**에 직접 연결됩니다: 설정 단계를 추가했고, [구성](#external-companion-apps), [Wear OS](../WearOS/WearOsSmartwatch.md), [원격 모니터링](../RemoteFeatures/RemoteMonitoring.md)에도 요약했습니다. Bluejay 워치: GTS 단종, 현재 모델 업데이트 @psonnera
- [AAPS Builder로 브라우저 빌드](#aaps-builder): 빌드 워크플로 버전 6. 이제 빌드 단계는 검토된 정확한 버전의 GitHub 도구와 빌드 머신을 사용합니다. 그리고 `KEYSTORE_SET` secret에 잘못된 텍스트를 붙여 넣으면 빌드가 이를 분명하게 설명합니다. [설정 페이지](#aaps-builder-setup)가 이제 문서의 일부이며 번역됩니다. GitHub 사용자 이름을 확인하고, secret, "Page not found"(404), GitHub 앱에 대한 도움말이 더 분명해졌습니다. `.github/workflows/build.yml`에 버전 5 이하로 적혀 있으면 [AAPS 업데이트](#aaps-builder-updates)의 설명대로 이 파일을 교체하십시오 @psonnera
- [AAPS 웹 설치 프로그램](#web-installer): 이제 다른 페이지처럼 번역되는 문서 페이지입니다. 이전 주소도 계속 작동합니다 @psonnera
- [AAPS Builder로 브라우저 빌드](#aaps-builder): 빌드 워크플로 버전 3에서 `aapsclient3Release` 변형(**AAPSClient3**, AAPS 4.0 이상)이 추가되었습니다. 이를 빌드하려면 [AAPS 업데이트](#aaps-builder-updates)의 설명대로 `.github/workflows/build.yml`을 교체하십시오 @psonnera
- [Dexcom G7](../CompatibleCgms/DexcomG7.md): 새로 설치하면 더 이상 작동하지 않는 패치된 Dexcom G7 앱(DiaKEM) 삭제 @psonnera
- [AAPS Builder로 브라우저 빌드](#aaps-builder): 빌드 워크플로 버전 2. 자동 주간 빌드가 없어졌습니다 (일정 없음, `AUTO_BUILD` / `AUTO_VARIANT` 변수 없음, `built/…` 태그 없음): 모든 빌드는 사용자가 직접 시작하고 버전과 변형도 사용자가 선택합니다. 워크플로는 사용자의 저장소에 대해 읽기 권한만 가집니다. `.github/workflows/build.yml`에 버전 1로 적혀 있으면 [AAPS 업데이트](#aaps-builder-updates)의 설명대로 이 파일을 교체하십시오. 모든 단계에 스크린샷 추가 @psonnera
- [AAPS Builder로 브라우저 빌드](#aaps-builder): 빌드 워크플로가 이제 이 문서의 일부입니다. 템플릿 저장소가 없습니다: 비어 있는 비공개 저장소를 만들고 설정 페이지에서 워크플로를 추가합니다 (새 2단계). 워크플로는 더 이상 외부 저장소에서 업데이트를 확인하지 않습니다. 이전 템플릿으로 저장소를 만들었다면 [AAPS 업데이트](#aaps-builder-updates)의 설명대로 `.github/workflows/build.yml`을 설정 페이지의 워크플로로 교체하십시오 @psonnera
- 새 페이지 [AAPS Builder로 브라우저 빌드](#aaps-builder): 이 사이트에 있는 설정 페이지로 Android 휴대폰에서 AAPS를 빌드합니다. 자동 주간 빌드가 있고 준비 파일이 필요 없습니다. 이 페이지가 브라우저 빌드의 Android 설명을 대신합니다 (File Manager Plus 페이지 삭제). AAPS Builder 제작 @dio99, 문서 @psonnera

## 2026년 8월

- [AAPS 전송 및 설치](../SettingUpAaps/TransferringAndInstallingAaps.md): *Android 개발자 인증* 페이지를 설치 안내에 합치고, [웹 설치 프로그램](#android-developer-verification-web)(브라우저에서 바로 APK 설치, 인증 대상 아님)과 무선 ADB를 추가했습니다 @psonnera

## 2026년 7월

- [APS와 AAPS 소개](../Getting-Started/Introduction.md): APS 섹션의 정확성 검토. Frontiers 인용 제목과 링크를 고치고, 현재 시장 안내가 아니라 배경 자료로 소개했습니다. 이중 호르몬과 완전 폐쇄 루프에 대한 설명을 업데이트하고, 컨트롤러가 항상 휴대폰 앱은 아니라는 점을 분명히 했습니다. 상업 브랜드 이름과 출처 없는 사용자 수를 삭제하고, OS-AID를 *Open-Source Automated Insulin Delivery*로 고쳤습니다 @psonnera
- [용어](../UsefulLinks/Glossary.md): **AID**, **FCL**, **HCL**, **OS-AID** 항목을 추가하고, **APS**와 **Closed Loop**에서 서로 링크했습니다 @psonnera
- 새 페이지 [Android 개발자 인증](#android-developer-verification): 곧 시행될 Google의 인증 요건이 직접 빌드한 앱의 설치에 미치는 영향과 무료 설치 방법 (ADB, 고급 절차, 제한된 배포 계정) @psonnera

## 2026년 6월

- [브라우저 빌드](#browser-build): 먼저 결정하는 여러 페이지 흐름으로 재구성 (Fork → 키 저장소 옵션 1/옵션 2, 기기마다 별도 페이지 → Google Drive → 빌드 → 문제 해결). 중첩 탭을 없애고 File Manager Plus 설치를 눈에 잘 띄는 단계로 만듦 @psonnera
- [APS와 AAPS 소개](../Getting-Started/Introduction.md): 용어를 *DIY*에서 *OS-AID*(Open-Source Automated Insulin Delivery)로 바꾸고, Trio와 Stelo를 추가하고, 펌프/CGM 호환 표를 업데이트했습니다 @tmhastings

## 2026년 3월

- [명령줄 빌드 옵션 추가](../SettingUpAaps/CLIBuild.md) @je-l
- *Computer Build*의 이름을 *Android Studio Build*로 변경. URL을 위해 파일 이름을 그대로 유지.

## 2025년 1월

- [3.4](#version3400) 릴리스 및 문서 업데이트 모음 (마법사, 컴퓨터 빌드 버전, 구성)
- CGM 목록 업데이트. Dexcom G5, Tomato, Glimp 삭제.
- [위치 순환 UI](#Aapsscreens-site-rotation)
- [실행 모드](#AapsScreens-running-mode)
- [Autotune](../AdvancedOptions/Autotune.md)

## 2025년 12월

- @robrub의 [프로파일 조정](../GettingHelp/ProfileTuning.md)

## 2025년 10월

- DiaKEM: 서버 업그레이드 후 새로 설치하면 작동하지 않음 @psonnera
- Libre 2 패치된 앱 삭제 (더 이상 쓰이지 않음): 새 센서와 작동하지 않음 @psonnera
- Omnipod DASH 페이지 다시 작성 @XiTatiON

## 2025년 8월

- 버전과 Android Studio 사전 요구 사항 업데이트
- [3.3.2.1](#version3321) 릴리스 추가, Android 16 관련 내용 삭제 (수정됨)
- [브라우저 빌드](#browser-build) 추가 @Angus

## 2025년 5월

- [3.2.0.4 업그레이드 페이지](#update-aaps-3204) 추가 @psonnera

## 2025년 1월

- 빠른 마법사 [길게 누르기 기능](#Preferences-quick-wizard) @emilise
- [DynamicISF](../DailyLifeWithAaps/DynamicISF.md) 페이지 다시 작성 @emilise

## 2024년 12월

- [3.3 버전](#version3300) 문서 @emilise

## 2024년 11월

- [AAPS 프로파일](../SettingUpAaps/YourAapsProfile.md) 업데이트 @emilise
- [Wear OS 스마트워치](../WearOS/BuildingAapsWearOS.md) 내용 재구성 @psonnera

## 2024년 10월

- 여러 페이지 업데이트:
  - [얼마나 걸립니까?](#preparing-how-long-will-it-take), [구성 요소 개요](../Getting-Started/ComponentOverview.md), [목표 완료하기](../SettingUpAaps/CompletingTheObjectives.md), [AAPS 프로파일](../SettingUpAaps/YourAapsProfile.md), [구성](../SettingUpAaps/ConfigBuilder.md) 및 [설정](../SettingUpAaps/Preferences.md), [AAPS 화면](../DailyLifeWithAaps/AapsScreens.md) @emilise
  - [COB 계산](../DailyLifeWithAaps/CobCalculation.md), [동적 ISF](../DailyLifeWithAaps/DynamicISF.md) @UnderCliffe10
- [Android Studio Ladybug 빌드 방법](../SettingUpAaps/BuildingAaps.md) @tanja
- 기술 작업 (문서 배포 과정, 파일 구성 등) @psonnera & @emilise

***

2022년 3월부터 2024년 9월까지의 이력 없음

3.2 개편과 함께 더 이상 필요 없는 일부 정보가 삭제되었습니다. 이전 문서 버전에서 찾을 수 있습니다:

AAPS 3.1 문서는 [여기](https://androidaps.readthedocs.io/en/3.1/index.html)에 있습니다.

***

```{dropdown} Older updates (2019 to 2022)
**2022년 2월**

- [혈당 품질 경고 표시](#aaps-screens-bg-warning-sign) @tanja
- [Medtronic 펌프 업데이트](../CompatiblePumps/MedtronicPump.md) @dottedfingertips
- [AAPS 3.0 업데이트 후 필요한 확인 사항](Update3_0.md) @tanja
- [Omnipod DASH](../CompatiblePumps/OmnipodDASH.md) @Freloner @robertrub @vanelsberg
- AAPS 3.0용 문서 업데이트 (일부) @xJoe
- [AAPS 3.0용 Wear OS](../WearOS/WearOsSmartwatch.md) @peterleimbach

**2022년 1월**

- [Android Studio 문제 해결](../GettingHelp/TroubleshootingAndroidStudio.md) - 업데이트 @tanja

**2021년 12월**

- [APK 빌드](../SettingUpAaps/BuildingAaps.md) - Android Studio Arctic Fox | 2020.3.1 업데이트 @tanja
- [Dana-i](../CompatiblePumps/DanaRS-Insulin-Pump.md) 정보 추가 @MilosKozak

**2021년 11월**

- Libre 2 센서 보정을 위한 좋은 방법
- [ISF](../UsefulLinks/FAQ.md) 영향에 대한 설명 다시 작성
- [Android Studio 문제 해결](../GettingHelp/TroubleshootingAndroidStudio.md) 업데이트
- 패치된 [Dexcom](../CompatibleCgms/DexcomG6.md) 앱은 더 이상 쓰이지 않으므로 삭제

**2021년 10월**

- AAPS 3.0 베타 [릴리스 노트](ReleaseNotes.md)

**2021년 9월**

- [AAPS 앱 빌드](#Building-APK-recommended-specification-of-computer-for-building-apk-file)를 위한 권장 컴퓨터 사양

**2021년 6월**

- [워치 페이스 사이드로드](../WearOS/WearOsSmartwatch.md)

**2021년 4월**

- Omnipod 및 Medtronic 펌프용 [통신 장치](#CompatiblePumps-additional-communication-device) 목록
- [Nightscout](#Nightscout-manual-nightscout-setup)의 AAPS 예측

**2021년 3월**

- 개발자 소통 채널을 gitter에서 [discord](https://discord.gg/4fQUWHZ4Mw)로 옮김

**2021년 2월**

- 새 탐색 바와 [언어 전환](../NavigateDoc/ChangeLanguageVersion.md)

**2021년 1월**

- [동작 탭](#screens-action-tab) - 'AAPS 화면' 페이지에 자세한 설명 추가
- [Build Your Own Dexcom App](#DexcomG6-if-using-g6-with-build-your-own-dexcom-app)과 함께 사용하는 Dexcom G6
- Libre smart reader [배터리 잔량](#screens-sensor-level-battery)
- [목표](#objectives-objective3) - 새 질문
- 기타 [새 AAPS 2.8.0 기능](#Releasenotes-version-2-8-0)

**2020년 12월**

- [Libre 2](../CompatibleCgms/Libre2.md) - 패치된 앱은 미국 센서와 작동하지 않음
- [OpenAPS 고정 한계값](#Open-APS-features-overview-of-hard-coded-limits)
- Sony Smartwatch 3에 Google Play 서비스 수동 설치

**2020년 10월**

- Accu-Chek Combo - [서머타임(DST) 시간 조정](#time-adjustment-daylight-savings-time-dst) 업데이트
- Accu-Chek Insight - [절대값 업로드](#Accu-Chek-Insight-Pump-settings-in-aaps) 옵션
- 로그 - [폴더 위치](../GettingHelp/AccessingLogFiles.md)에 대한 자세한 설명
- Omnipod Eros - 상태 업데이트
- [SMS 명령 - 시간 동기화](../RemoteFeatures/SMSCommands.md)

**2020년 9월**

- 새 AAPS 버전 2.7에 맞춘 대규모 업데이트
- 자세한 내용은 [릴리스 노트](#Releasenotes-version-2-7-0)를 참조하십시오

**2020년 6월**

- Libre 2 - 패치된 Libre Link 앱과 Bluetooth 트랜스미터 사용에 대한 자세한 설명
- Libre 2와 함께 [시간대 여행](../DailyLifeWithAaps/TimezoneTraveling-DaylightSavingTime.md)

**2020년 5월**

- [확장 볼러스는 Dana + Insight 펌프에서만 사용 가능](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Insight 진동 끄기](#Accu-Chek-Insight-Pump-vibration) (펌웨어 3.x만 해당)
- 개방 루프 모드에서 알림 수를 줄이기 위한 [최소 요청 변경](#Preferences-minimal-request-change)
- 패치된 Libre Link 앱 - 올바르게 패치되었는지 확인
- [예측선](#aaps-screens-prediction-lines) - 자세한 설명

**2020년 4월**

- 인슐린을 지난 시간으로 입력 (예: 주사기로 주입한 경우)
- 다음 master 버전에서 Android 6 지원이 중단됩니다

**2020년 3월**

- [Android Studio 3.6.1로 apk 빌드](../SettingUpAaps/BuildingAaps.md)
- [펌웨어 v3의 DanaRS](../CompatiblePumps/DanaRS-Insulin-Pump.md)는 **현재 AAPS와 함께 사용할 수 없습니다!**
- [확장 볼러스와 개방 루프로 전환](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [Android Studio 3.6.1로 apk 업데이트](../Maintenance/UpdateToNewVersion.md)

**2020년 2월**

- 자동화 주의 사항
- [Autosens](#Open-APS-features-autosens) - 짧은 설명
- 케어포털 대안
- [확장 볼러스](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only) 기능 - 폐쇄 루프가 비활성화됩니다
- 새 [로컬 프로파일 플러그인](../SettingUpAaps/ConfigBuilder.md)
- 구성 예시 - Dexcom G6 업데이트
- [버전 2.6.0](#Releasenotes-version-2-6-0) - 주요 새 기능
- [워치 컴플리케이션](../WearOS/WearOsSmartwatch.md)

**2020년 1월**

- 잘못된 탄수화물 입력을 고치는 [수동 탄수화물 교정](#screens-bolus-carbs)
- 문서 편집 시 [이미지 크기](../SupportingAaps/HowToEditTheDocs.md)

**2019년 12월**

- [Android Auto](../RemoteFeatures/AndroidAuto.md) - 스크린샷과 함께 설정 방법
- [Accu-Chek Insight 및 Autotune](#Accu-Chek-Insight-Pump-settings-in-aaps) - 함께 사용하기 위한 해결 방법
- [Glimp](#Config-Builder-bg-source) - 버전 4.15.57 이상 지원
- [워치 페이스](../WearOS/WearOsSmartwatch.md) - 대규모 업데이트, 훨씬 자세한 설명
- [워치 페이스 컴플리케이션](#Watchfaces-complications) - 좋아하는 워치 페이스에서 AAPS 데이터 사용

**2019년 11월**

- [자동화 - 루프를 비활성화하면 자동화도 비활성화](../DailyLifeWithAaps/Automations.md)
- [Dexcom G6 트랜스미터 교체 업데이트](#xdrip-replace-transmitter)
- [확장 볼러스 - 루프에서 작동하지 않는 이유](#Extended-Carbs-extended-bolus-and-switch-to-open-loop-dana-and-insight-pump-only)
- [FAQ - 운동](#FAQ-sports)
- [홈 화면 - 그래프의 선](#aaps-screens-main-graph)
- [Insight - NS Client에서 절대값 비활성화](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [Medtronic 펌프 - 중복 항목이 생길 수 있음](../CompatiblePumps/MedtronicPump.md)
- [새 Freestyle Libre 2 튜토리얼](../CompatibleCgms/Libre2.md)
- [퍼센트를 사용한 프로파일 전환 - 예시](../DailyLifeWithAaps/ProfileSwitch-ProfilePercentage.md)
- [SMS 명령 업데이트](../RemoteFeatures/SMSCommands.md)
- [Android Studio 문제 해결](../GettingHelp/TroubleshootingAndroidStudio.md)
- [문제 해결 - 링크 모음](../GettingHelp/GeneralTroubleshooting.md)
- 업데이트 - 경험 많은 사용자를 위한 빠른 안내
- 문서 - [편집](#edit-the-docs-code-syntax) 및 [번역](#translations-translation-of-the-documentation) 업데이트.

**2019년 10월**

- [AAPS 버전 2.5](#Releasenotes-version-2-5-0) 업데이트 (특히 [업데이트 페이지](../Maintenance/UpdateToNewVersion.md))
- [Accu-Chek Insight - 로그 옵션](#Accu-Chek-Insight-Pump-settings-in-aaps)
- [COB 계산을 별도 페이지로 이동](../DailyLifeWithAaps/CobCalculation.md)
- [COB - 잘못된 COB 값 감지](#CobCalculation-detection-of-wrong-cob-values)
- [Dexcom G6 관련 문제 해결](#DexcomG6-troubleshooting-g6)
- [목표 업데이트 버전 2.5](../SettingUpAaps/CompletingTheObjectives.md)
- [설정 업데이트](../SettingUpAaps/Preferences.md)
- [SGLT-2 억제제 - 루프 사용 중에는 사용하지 마십시오](#PreparingForAaps-no-sglt-2-inhibitors)
- [SMS 명령 문제 해결](#SMSCommands-troubleshooting)
- [xDrip - G6 트랜스미터 교체 업데이트](#xdrip-replace-transmitter)

**2019년 9월**

- [자동화](../DailyLifeWithAaps/Automations.md)
- [볼러스 계산기](#AapsScreens-wrong-cob-detection) - 느린 탄수화물 흡수
- [Nightscout 보안](#Nightscout-security-considerations)
- [프로파일 시간 이동](#ProfileSwitch-ProfilePercentage-time-shift-of-the-circadian-percentage-profile) (자세한 설명)
- [원격 모니터링](../RemoteFeatures/RemoteMonitoring.md)
- [폐쇄 루프 시스템이란 무엇입니까?](#Introduction-what-does-hybrid-closed-loop-mean)

**2019년 8월**

- Dexcom G6 패치된 앱 지역
- [Dexcom G6 새 트랜스미터](#xdrip-connect-g6-transmitter-for-the-first-time) ("firefly" / 8G...)
- 무엇이 필요합니까? - 새 구조 및 추가 정보
- 새 구조
```
