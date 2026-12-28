# Kalkulace COB

## Jak AAPS počítá hodnotu COB?

Když uživatel zadá sacharidy jako součást jídla nebo jako korekční sacharidy, **AAPS** je přičte k aktuálním aktivním sacharidům (**COB**). **AAPS** pak počítá vstřebávání sacharidů uživatele podle pozorovaných odchylek jeho **glykémie**. Rychlost vstřebávání závisí na faktoru citlivosti na sacharidy (**CSF**). Nejde o nastavení v **profilu** uživatele. **AAPS** ho počítá z nastavení **ISF/I:C** a udává, o kolik mg/dl zvýší 1 g sacharidů **glykémii** uživatele.

## Faktor citlivosti na sacharidy

**AAPS** používá tento vzorec:

- absorbed_carbs = deviation * ic / isf.

Vliv na **profil** uživatele:

- _zvýšení_ **IC** – zvýší množství sacharidů vstřebaných každých 5 minut, a tím zkrátí celkovou dobu vstřebávání;

- _zvýšení_ **ISF** – sníží množství sacharidů vstřebaných každých 5 minut, a tím prodlouží celkovou dobu vstřebávání; a

- _změna_ **procenta profilu** – zvýší nebo sníží obě hodnoty, a proto nemá vliv na dobu vstřebávání sacharidů.

Pokud má například **profil** uživatele **ISF** 100 a **I:C** 5, bude faktor citlivosti na sacharidy uživatele 20. Za každých 20 mg/dl, o které **glykémie** uživatele stoupne, **AAPS** započítá 1 g sacharidů jako vstřebaný. Výpočet **COB** ovlivňuje také kladný **IOB**. Pokud tedy **AAPS** předpovídá, že **glykémie** uživatele kvůli **IOB** klesne o 20 mg/dl, a místo toho zůstane stabilní, **AAPS** také započítá 1 g sacharidů jako vstřebaný.

Sacharidy se budou vstřebávat také způsoby popsanými níže, podle toho, jaký algoritmus citlivosti si uživatel v **AAPS** vybral.

(cob-calculation-oref1)=
## Citlivost sacharidů – Oref1

Nevstřebané sacharidy se po zadané době odříznou:

![Oref1](../images/cob_oref0_orange_II.png)

![Graf COB s odříznutím Oref1](../images/cob_oref0_orange_I.png)

```{admonition} Older screenshot
:class: note
Snímek obrazovky výše je ze starší verze **AAPS** – v **AAPS** 4 vypadají grafy trochu jinak, ale graf **COB** obsahuje stejné informace.
```

S Oref1 odečte **AAPS** z COB každých 5 minut alespoň [min_5m_carbimpact](#Preferences-min_5m_carbimpact). COB jídla tedy klesne na nulu nejpozději za: sacharidy × faktor citlivosti na sacharidy ÷ min_5m_carbimpact × 5 minut.

Například při 15 g sacharidů, faktoru citlivosti na sacharidy 6,4 mg/dl na gram a min_5m_carbimpact 8 klesne COB na nulu nejpozději za 15 × 6,4 ÷ 8 × 5 = 60 minut. Pokud se jídlo vstřebává pomaleji, než vychází z tohoto výpočtu, ukáže COB hodnotu 0 dřív, než se všechny sacharidy vstřebají.

## Citlivost sacharidů – WeightedAverage

Vstřebávání se počítá tak, aby po zadané době bylo COB = 0:

![AAPS, Vážený průměr](../images/cob_aaps2_orange_II.png)

U pluginů Sensitivita AAPS a Sensitivita vážený průměr není minimální vstřebávání sacharidů pevná hodnota. **AAPS** vydělí sacharidy každého jídla hodnotou **Maximální doba absorpce**. Například když je **Maximální doba absorpce** 6 hodin, z 15 g sacharidů ubude každou hodinu alespoň 2,5 g.

Pokud se místo hodnoty vypočtené z odchylek **glykémie** použije minimální vstřebávání sacharidů (min_5m_carbimpact), objeví se v grafu **COB** oranžová tečka.

(CobCalculation-detection-of-wrong-cob-values)=
## Zjišťování nesprávných hodnot COB

**AAPS** uživatele upozorní, pokud se chystá dát bolus s **COB** z předchozího jídla a algoritmus vyhodnotí aktuální výpočet **COB** jako nesprávný. V takovém případě uživateli po použití bolusové kalkulačky zobrazí na potvrzovací obrazovce další nápovědu.

### Jak AAPS zjišťuje nesprávné hodnoty COB?

Za normálních okolností __AAPS__ zjišťuje vstřebávání sacharidů podle odchylek **glykémie**. Pokud uživatel zadal sacharidy, ale **AAPS** nedokáže jejich odhadované vstřebávání zjistit z odchylek **glykémie**, použije k výpočtu vstřebávání metodu [min_5m_carbimpact](#Preferences-min_5m_carbimpact) (takzvaný „fallback“, náhradní výpočet). Protože tato metoda počítá jen minimální vstřebávání sacharidů a nebere v úvahu odchylky **glykémie**, může vést k nesprávným hodnotám COB.

![Nápověda při nesprávné hodnotě COB](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Na snímku obrazovky výše se 66 % času počítalo vstřebávání sacharidů pomocí min_5m_carbimpact místo hodnoty zjištěné z odchylek. To znamená, že uživatel mohl mít méně **COB**, než vypočítal algoritmus.

### Jak se vypořádat s tímto varováním?

- Zvažte zrušení ošetření – stiskněte „Zrušit“ místo OK.
- Spočítejte nadcházející jídlo znovu v bolusové kalkulačce a nechte **COB** nezaškrtnuté.
- Pokud potřebujete korekční bolus, zadejte ho ručně.
- Dejte pozor, abyste se nepředávkovali a nevrstvili inzulín!


(cob-calculation-why-not-detected)=
### Proč algoritmus nedetekuje COB správně?

Může to být proto, že:
- Uživatel možná při zadávání sacharidů jejich množství přecenil.
- Aktivita / cvičení po předchozím jídle.
- Inzulínosacharidový poměr (I:C) je potřeba upravit.
- Jídlo se vstřebává pomaleji, než je minimální vstřebávání sacharidů (viz [Citlivost sacharidů – Oref1](#cob-calculation-oref1)).
- Hodnota [min_5m_carbimpact](#Preferences-min_5m_carbimpact) je špatná (výchozí hodnota je 8, používá se jen s pluginem **Sensitivita Oref1**).


## Ruční korekce zadaných sacharidů

Pokud bylo množství sacharidů přeceněno nebo podceněno, lze to opravit na obrazovce **Historie ošetření**, jak je popsáno [zde](#screens-bolus-carbs).


## Korekce sacharidů – jak smazat záznam sacharidů z ošetření


Obrazovku **Historie ošetření** lze použít k opravě chybného záznamu sacharidů tak, že ho smažete. Může to být proto, že uživatel zadal příliš mnoho nebo příliš málo sacharidů:

![Smazání záznamu sacharidů z historie ošetření](../images/treatments_history_delete_carbs.png)

1. Zkontrolujte a zapamatujte si aktuální **COB** a **IOB** na hlavní obrazovce **AAPS**.
2. Otevřete **Historii ošetření** (postranní nabídka → *Historie ošetření*), karta **Sacharidy a bolusy**. Podle typu pumpy se sacharidy mohou zobrazit společně s inzulínem na jednom řádku, nebo jako samostatný záznam (např. u Dana RS).
3. **Dlouze stiskněte** chybný záznam sacharidů – seznam se přepne do **režimu výběru** se zaškrtávacím políčkem na každém řádku a záznam bude zaškrtnutý (označeno **1** výše). Zaškrtněte i všechny další záznamy, které chcete odstranit.
4. Klepněte na ikonu **🗑 Smazat** v horní liště (označeno **2**) a potvrďte – potvrzovací dialog přesně ukáže, co se odstraní.
5. Zkontrolujte, že se sacharidy úspěšně odstranily, tak, že znovu zkontrolujete **COB** na hlavní obrazovce **AAPS**.
6. Totéž udělejte pro **IOB**, pokud je jen jeden řádek se sacharidy i inzulínem.
7. Pokud se sacharidy neodstraní správně a přidají se další sacharidy podle postupu v této části, bude hodnota **COB** příliš vysoká a **AAPS** by mohl podat příliš mnoho inzulínu.
8. Zadejte správné množství sacharidů v dialogu **Sacharidy** (**Ošetření** → **Sacharidy**) a nastavte správný čas události.
9. Pokud byl jen jeden řádek se sacharidy i inzulínem, měl by uživatel znovu přidat i množství inzulínu. Nezapomeňte nastavit správný čas události a po potvrzení nového záznamu zkontrolujte **IOB** na hlavní obrazovce.

