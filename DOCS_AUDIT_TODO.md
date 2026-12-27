# AAPS 4.0 docs: what is left to do (docs/EN, dev, refreshed 2026-12-05)

Merged from V4_STALENESS_AUDIT.md and IMAGE_AUDIT.md on 2026-11-08; only open work is listed, grouped by what unblocks it. Per-row evidence of the earlier image audit is archived outside the repo in `../IMAGE_AUDIT_archive_2026-10-19.md`. When an item is done, delete it here.

Refreshed 2026-12-05 at 20b7ca0 (dev, AAPS 4.0.1). Since 2026-11-08: DASH lost 5 old screens (Update Dash pictures, b02a943…b9a3f0a); the 2026-11-08 image renaming/moving (3f08ba5, 3c0285b) only renamed files, so those items stay open under their new names. Line numbers are as of this refresh.

Rules that still apply:
- Keep an old image until a current image on the same page shows the same thing (a gap is worse than an old picture). Every old pump screenshot already carries an "Older screenshot" admonition (except Medtronic, see group 7).
- Device IDs (MAC/Bluetooth addresses, pod/pump serials) are not blurred; only usernames and similar personal details are.
- Image sizes: web 1050 px max, app screens 500 px, watch 360 px; match sibling images on the page. (All 29 images added or changed since 2026-11-08 are within the caps.)
- Follow the checked-out docs branch: docs dev ↔ app upstream/dev, docs master ↔ app upstream/master.

| # | Group | Items | Needs |
|---|---|---|---|
| 0 | 4.0.1 capture run leftovers | 2 | you (crop/place or drop) |
| 1 | Text decisions | 2 | you |
| 2 | Third-party screens | 10 | a computer, test accounts (Crowdin, GitHub), Android Auto, an iPhone |
| 3 | Diagrams | 4 | you (hand-made, AAPS_Schema_v4.pptx) |
| 4 | Wear OS watch | 3 | a real watch or a paired Wear OS emulator |
| 5 | Accounts / setup | 2 | Open Humans test account; SMS numbers on the emulator (ask first) |
| 6 | Real loop data | 4 | real data or a second pump driver |
| 7 | Pump hardware | 8 pumps + Huawei | real devices or community screenshots |

## 0. 4.0.1 capture run leftovers (docs/EN/images/_capture, gitignored)

- [ ] **Staged 2026-12-05, not placed** (full 500×889 screens): `main/main_status_row_expanded` (Virtual "Patch pump": no Cannula row, no Prime/Fill, sensor age "-"; AapsScreens.md:285 and GeneralCGMRecommendation.md:39 need a pump with a cannula row and a sensor age: recapture), `main_profile_switch` (only composite state 2 was captured; state 3, the 1 h time shift, is missing: recapture states 1–3 together), `v4/Configuration/configuration_plugins_2` (scrolled, no docs reference), `main/main_screen_top_bar_hidden` (NEW default 4.0.1 look with the top bar hidden; no docs reference yet: decide whether AapsScreens.md should show it). Placed: 0ab2618 (Home_Homescreen, loop_dialog_*, main_screen_loop_*, bubble, pump disconnected, configuration menu/plugins) and 2026-12-05 uncommitted (main_chip_iob, main_chip_temp_basal, main_notification_panel, main_temp_target composite).
- [ ] **Raw captures from 2026-11-23..28** in `_capture/` root (22 `Screenshot_*.png` + 7 UUID `.jpg`, probably the DASH run): delete once you have confirmed nothing else is needed from them.

## 1. Text decisions

- [ ] **Getting-Started/CompatiblesCgms.md:45**: Tomato (MiaoMiao) is listed on the Libre 1 row only (ConfigBuilder.md:220 lists it as a general BG source). Add it to Libre 2/2+ if you know it is supported there.
- [ ] **GettingHelp/TroubleshootingAndroidStudio.md:160** and **Maintenance/UpdateAaps3204.md:165**: alt text "Select JDK 17" while AAPS 4.0 builds with JDK 21. Fix the alt text now; the screenshot itself is in group 2.

## 2. Third-party screens (computer, accounts)

- [ ] **TroubleshootingAndroidStudio.md:160** `studioTroubleshooting/163_JDKSelection.png` (2025-02, JDK 17 shown) and **:188** `10_GradleOfflineMode.png` (2022): current Android Studio.
- [ ] **UpdateAaps3204.md:92–165**: 8 remote readthedocs images (3.1/3.2 builds) never checked.
- [ ] **RemoteControl.md:302, 308** `github_release_wear_aapsclient_apk.png`, `save_as_wear_aapsclient_apk.png` (renamed from the hashed names, same pictures): GitHub download shots for the watch APK; verify against the AAPS Builder flow and rewrite the text first (desktop browser).
- [ ] **AndroidAuto.md:58, 64, 68, 72** `android_auto_07–10.png`: Android Auto 9.3 settings screens.
- [ ] **Translations.md:29, 54, 72, 101** `translations-click-strings`, `translation_WikiPage`, `_WikiTranslate`, `_WikiProofreadingmode`: pre-reorganisation Crowdin/docs tree; at :72 the text lists 7 items but the image has 6 callouts.
- [ ] **HowToEditTheDocs.md:26–56** `docs_pr_*.png` (the old PR3–PR7, renamed): 2018 GitHub UI, ~2000 px wide (over the 1050 px cap).
- [ ] **AccessingLogFiles.md:10** `aapslog.png`: Czech-language Windows Explorer (2018).
- [ ] **FollowingOnly.md:141** `following_xdrip4ios.png` (xDrip4iOS, renamed from the hashed name) and **DedicatedGoogleAccountForAaps.md:108** `Building-the-App/building_0009.png`.
- [ ] **SMSCommands.md:149, 157, 195** `remote-control-06/16.png` and **RemoteControl.md:143–207** `remote-control-24…31.png`: iPhone SMS and Nightscout iOS app shots (2023–2024). Content still valid; replace only for looks.

## 3. Diagrams (hand-made)

- [ ] **Introduction.md:333** `AAPS-overview-with-followers.png`: still says "NS Client (Android)" (→ AAPSClient).
- [ ] **RemoteControl.md:17** `remote_control_and_following/AAPS_overview_remote_control_01.png` (2024-11): not in the 2026-10-26 redraw batch; redraw from AAPS_Schema_v4.pptx if the 4.0 client control should appear.
- [ ] **FollowingOnly.md:105, 111, 117** `xDrip+_Nightscout_Follower`, `_Master_Sync`, `_Companion_Sync`.
- [ ] **RemoteMonitoring.md:3** `KidsMonitoring.png`.

## 4. Wear OS watch

- [ ] **Scenes.md:168** `v4/Scenes/scene_watch_confirm.png`: shows a scene tile ("Sleep"), not the ✓ confirmation page the text describes (also listed in the maintainer comment at :193).
- [ ] **ClientMasterControl.md:268** `SCREENSHOT NEEDED (optional)` marker: watch confirmation relayed from the master. Still the only such marker in docs/EN.
- [ ] **WearOsSmartwatch.md:344–346** "AAPSv2 watchface – Legend" (`wearos/Watchface_Legend.png`, 2019): the wear app only builds Circle, DigitalStyle and Custom now; check whether AAPSv2 still exists or the legend belongs to a custom watchface, then recapture or drop.

## 5. Accounts / setup

- [ ] **OpenHumans.md:63, 72** `OHUploader3.png`, `OHWeb.png` (2020): needs a test account (WiFi only / Charging only on; log out and remove the test data afterwards).
- [ ] **SMSCommands.md:186** `remote_control_and_following/SMSCommands.png` (2019): an SMS conversation. Enable SMS Communicator on the emulator with allowed numbers and use the emulator console `sms send` (ask first); the caregiver side cannot be shown that way.

## 6. Real loop data (not producible with Random BG)

- [ ] **KeyAapsFeatures.md:160** `main/main_target_modified_by_autosens.png` (the old Home2020_DynamicTargetAdjustment, renamed): needs autosens ≠ 100 % with "Sensitivity raises target" on. Random BG keeps the ratio at 1.0; the real sensor feed on the emulator may drift after hours (unverified). Otherwise a real phone.
- [ ] **Autotune.md:153** `Autotune/Autotune_13.png`: circadian on/off comparison; Random BG gives 0 % IC/ISF change, so both look identical.
- [ ] **CobCalculation.md:31** `cob_oref0_orange_I.png`: carbs still unabsorbed at the 6 h cut-off (a long dedicated emulator run might do it).
- [ ] **ConfigBuilder.md:331** `Screen_DifferentPump.png`: needs data from a second pump driver (Virtual Pump data is always accepted; the Dana simulators reset the registered pump, so not producible there).

## 7. Pump hardware (old images, all with "Older screenshot" notes)

Roughly by number of users.

- [ ] **Omnipod DASH** (OmnipodDASH.md, 8 left): Activate_Pod_3 :222, Activate_Pod_10 :268, Deactivate_Pod_4 :312 (progress), ACK_ALERTS_1–3 :361–374 (expiry alert), Pod_history_2 :399 (needs a filled history), Dash_settings_5 :450 (reminder slider).
- [ ] **Medtrum** (MedtrumNano.md): StartActivation :217 to ReadingActivationStatus :304 (13 activation/deactivation images, 2024-12), ResetAlarms :363 (suspended patch), SyncProgress :380. `medtrum_pump_screen_active.png` (:319) was captured on 2026-10-12: if you have a patch, this whole set may be doable.
- [ ] **Accu-Chek Combo** (Accu-Chek-Combo-Pump-v2.md): pairing-screen-3/4/5 :136–140, incorrect-pin :144, ⚠️ **combov2-tab-with-pairing :163** (the 1–9 field list in the text is v4 and no longer matches the image), tips-no-connection-to-pump :277.
- [ ] **Accu-Chek Insight** (Accu-Chek-Insight-Pump.md): Insight_Pairing2–4 :69–77, PairingInformation :81 (old DELETE PAIRING), Status2 :142, ResetBT :186.
- [ ] **EOPatch2** (EOPatch2.md): 18 `EOPatch/eopatch_*.png` (the old Bild7–24, renamed; 2022) :94–263.
- [ ] **Omnipod Eros** (OmnipodEros.md, largest set, ~90 pre-2022 images; line numbers unchanged since 2026-11-08):
  - Pump screen icons :98, :100 (the :100 caption still reads "Pod Management (Activate, Deactivate…)"), button icons :570–606 (Refresh, Silence Alerts, Set time, Suspend, Resume Delivery)
  - RileyLink_Setup_1–6 :129–135 (device list and "paired" result missing; scanning step :123 is v4)
  - Activate_Pod_1–15 :158–220 (the new Select Insulin and Site location steps have no image), Deactivate_Pod_1–10 :239–273
  - Suspend/Resume_Insulin_Delivery_1–4 :294–319, Acknowledge_Alerts_1–5 :338–365, Pod_History_1/2/4 :385–396
  - RileyLink_Bluetooth_Reset_1–5 :423–429, RileyLink_Statistics_Settings_1–2 :442 and History_1–2 :477 (History_2 still highlights Pod History)
  - Omnipod_Tab :506, Omnipod_Tab_Pod_Management :615 + the Pod Management icons :624–698 (the Pulse Log icon shows a button the text says no longer exists)
  - Omnipod_Settings_2 :723, :798 (⋮ > Omnipod Preferences; at :798 it no longer matches the Pair RileyLink text), RileyLink_Setup_2/Add_1–4/Remove_1–4 :798–819 (old REMOVE/SCAN flow)
- [ ] **Medtronic** (MedtronicPump.md): Medtronic04/05 :132–133 (RL Stats, 2019), no "Older screenshot" note yet.
- [ ] **Diaconn G8** (DiaconnG8.md): DiaconnG8_04 :33 (pair wizard), _08 :64 (paired pump screen), _15 :121 (careportal composite: may be reproducible by selecting Diaconn without hardware, unverified; the text says Manage > Pump Battery Change).
- [ ] **Huawei** (CompatiblePhones/Huawei.md:25, 37, 47): EMUI 8/9 images, page text is current (EMUI 12–15); needs a Huawei phone.

## App issues found while capturing (for AndroidAPS, not the docs; seen on 4.0.0-dev builds, not re-checked on 4.0.1)

- AAPS: History browser draws some secondary-graph x-axes squeezed; Temp Target screen opens with Activation date 1/1/70 until a preset is selected; wizard Patient type shows Max allowed bolus without a slider; Random BG stalls (no reading for 15+ min until AAPS restarts); after a TT expires, the target chip shows the old TT value in green until the next loop run.
- AAPSClient: re-selecting the current running mode gives "couldn't calculate the bolus"; Export settings does nothing; the client notices the master is offline only on an action; AAPSClient2 versionName has a "-aapsclient" suffix; a new client's full sync gets no treatment history.
- Wear: ignores dataset 3 (AAPSClient3 relay); its client3 green (64E86A) differs from the phone's (4CAF50).
