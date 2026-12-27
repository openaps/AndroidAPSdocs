# Obliczanie COB

## Jak AAPS oblicza wartość COB?

Gdy wprowadzasz węglowodany jako posiłek lub korektę węglowodanami, **AAPS** doda je do aktualnych aktywnych węglowodanów (**COB**). Następnie **AAPS** oblicza wchłanianie węglowodanów na podstawie zaobserwowanych odchyleń Twoich wartości **BG**. Szybkość wchłaniania zależy od współczynnika wrażliwości na węglowodany (**CSF**). Nie jest to ustawienie w Twoim **Profilu**. **AAPS** oblicza go na podstawie ustawień **ISF/I:C**. Mówi on, o ile mg/dl 1 g węglowodanów podniesie Twoją **BG**.

## Współczynnik wrażliwości na węglowodany (CSF)

**AAPS** używa wzoru:

- absorbed_carbs = deviation * ic / isf.

Zmiana w Twoim **Profilu** działa tak:

- _zwiększenie_ **IC** - zwiększa ilość węglowodanów wchłoniętych co 5 minut, więc skraca całkowity czas wchłaniania;

- _zwiększenie_ **ISF** - zmniejsza ilość węglowodanów wchłoniętych co 5 minut, więc wydłuża całkowity czas wchłaniania; a

- _zmiana_ **procentu profilu** - zwiększa/zmniejsza obie wartości, więc nie wpływa na czas wchłaniania węglowodanów.

Na przykład jeśli w Twoim **Profilu** **ISF** wynosi 100, a **I:C** wynosi 5, to Twój współczynnik wrażliwości na węglowodany wynosi 20. Na każde 20 mg/dl wzrostu Twojej **BG** **AAPS** uzna 1 g węglowodanów za wchłonięty. Dodatni **IOB** także wpływa na obliczanie **COB**. Jeśli więc **AAPS** przewiduje spadek Twojej **BG** o 20 mg/dl z powodu **IOB**, a glikemia pozostała stała, **AAPS** także uzna 1 g węglowodanów za wchłonięty.

Węglowodany są też uznawane za wchłonięte metodami opisanymi poniżej, zależnie od tego, który algorytm wrażliwości wybrano w Twoim **AAPS**.

(cob-calculation-oref1)=
## Wrażliwość a węglowodany - Oref1

Niewchłonięte węglowodany są usuwane po określonym czasie:

![Oref1](../images/cob_oref0_orange_II.png)

![Wykres COB z odcięciem w Oref1](../images/cob_oref0_orange_I.png)

```{admonition} Older screenshot
:class: note
Powyższy zrzut ekranu pochodzi ze starszej wersji **AAPS** — w **AAPS** 4 wykresy wyglądają nieco inaczej, ale wykres **COB** pokazuje te same informacje.
```

With Oref1, **AAPS** removes at least the [min_5m_carbimpact](#Preferences-min_5m_carbimpact) from COB every 5 minutes. So the COB of a meal reaches zero after, at the latest: carbs × Carb Sensitivity Factor ÷ min_5m_carbimpact × 5 minutes.

For example, with 15 g of carbs, a Carb Sensitivity Factor of 6.4 mg/dL per gram and a min_5m_carbimpact of 8, COB reaches zero after 15 × 6.4 ÷ 8 × 5 = 60 minutes at the latest. If the meal is absorbed more slowly than that, COB shows 0 before all the carbs are absorbed.

## Wrażliwość a węglowodany - WeightedAverage

Wchłanianie jest obliczane tak, aby po określonym czasie COB = 0:

![AAPS, Średnia ważona](../images/cob_aaps2_orange_II.png)

With Sensitivity AAPS and Sensitivity WeightedAverage, the minimal carbs absorption is not a fixed value. **AAPS** divides the carbs of each meal by the **Absorption max time**. For example, 15 g of carbs with an **Absorption max time** of 6 hours lose at least 2.5 g per hour.

Jeśli zamiast wartości obliczonej z odchyleń **BG** używane jest minimalne wchłanianie węglowodanów (min_5m_carbimpact), na wykresie **COB** pojawia się pomarańczowa kropka.

(CobCalculation-detection-of-wrong-cob-values)=
## Wykrywanie nieprawidłowych wartości COB

**AAPS** ostrzeże Cię, jeśli zamierzasz podać bolus z **COB** z poprzedniego posiłku, a algorytm uzna obecne obliczenie **COB** za nieprawidłowe. W takim przypadku pokaże dodatkową podpowiedź na ekranie potwierdzenia po użyciu kalkulatora bolusa.

### Jak AAPS wykrywa nieprawidłowe wartości COB?

Zwykle __AAPS__ wykrywa wchłanianie węglowodanów na podstawie odchyleń **BG**. Jeśli wprowadzisz węglowodany, ale **AAPS** nie może wykryć ich wchłaniania na podstawie odchyleń **BG**, do obliczenia wchłaniania użyje metody [min_5m_carbimpact](#Preferences-min_5m_carbimpact) (tzw. „fallback”, metoda zapasowa). Ta metoda oblicza tylko minimalne wchłanianie węglowodanów, bez uwzględnienia odchyleń **BG**, więc może dać nieprawidłowe wartości COB.

![Podpowiedź o nieprawidłowej wartości COB](../images/v4/Screens/Calculator_SlowCarbAbsorption.png)

Na powyższym zrzucie ekranu przez 66% czasu wchłanianie węglowodanów było obliczane z min_5m_carbimpact zamiast z wartości wykrytej z odchyleń. Oznacza to, że możesz mieć mniej **COB**, niż obliczył algorytm.

### Co zrobić z tym ostrzeżeniem?

- Rozważ anulowanie leczenia - naciśnij „Anuluj” zamiast OK.
- Oblicz nadchodzący posiłek jeszcze raz w kalkulatorze bolusa, bez zaznaczania **COB**.
- Jeśli potrzebujesz bolusa korekcyjnego, wprowadź go ręcznie.
- Uważaj, aby nie podać za dużo insuliny i nie nakładać dawek insuliny!


(cob-calculation-why-not-detected)=
### Dlaczego algorytm nie wykrywa poprawnie COB?

Możliwe przyczyny:
- Możliwe, że wprowadzono za dużo węglowodanów.
- Aktywność / wysiłek fizyczny po poprzednim posiłku.
- Trzeba dostosować I:C.
- The meal is absorbed more slowly than the minimal carbs absorption (see [Carbs Sensitivity - Oref1](#cob-calculation-oref1)).
- Wartość [min_5m_carbimpact](#Preferences-min_5m_carbimpact) jest błędna (domyślnie 8 z SMB, 3 z AMA).


## Ręczna korekta wprowadzonych węglowodanów

Jeśli wprowadzono za dużo lub za mało węglowodanów, możesz to poprawić na ekranie **Historia leczenia**, jak opisano [tutaj](#screens-bolus-carbs).


## Korekta węglowodanów - jak usunąć wpis węglowodanów z leczenia


Na ekranie **Historia leczenia** możesz poprawić błędny wpis węglowodanów, usuwając go. Może to wynikać z tego, że wprowadzono za dużo lub za mało węglowodanów:

![Usuwanie wpisu węglowodanów z historii leczenia](../images/treatments_history_delete_carbs.png)

1. Sprawdź i zapamiętaj aktualne **COB** i **IOB** na ekranie głównym **AAPS**.
2. Otwórz **Historia leczenia** (menu boczne → *Historia leczenia*), zakładka **Węglowodany i bolus**. Zależnie od pompy węglowodany mogą być pokazane razem z insuliną w jednej linii albo jako osobny wpis (np. w Dana RS).
3. **Naciśnij i przytrzymaj** błędny wpis węglowodanów — lista przejdzie w **tryb wyboru** z polem wyboru w każdej linii, a wpis zostanie zaznaczony (oznaczenie **1** powyżej). Zaznacz też inne wpisy, które chcesz usunąć.
4. Dotknij ikony **🗑 Usuń** na górnym pasku (oznaczenie **2**) i potwierdź — okno potwierdzenia pokazuje dokładnie, co zostanie usunięte.
5. Upewnij się, że węglowodany zostały usunięte, sprawdzając ponownie **COB** na ekranie głównym **AAPS**.
6. Zrób to samo dla **IOB**, jeśli była tylko jedna linia z węglowodanami i insuliną.
7. Jeśli węglowodany nie zostaną usunięte zgodnie z planem, a dodatkowe węglowodany zostaną dodane tak, jak opisano w tej sekcji, wartość **COB** będzie za wysoka i **AAPS** może podać za dużo insuliny.
8. Wprowadź poprawną ilość węglowodanów w oknie **Węglowodany** (**Leczenie** → **Węglowodany**) i ustaw poprawny czas zdarzenia.
9. Jeśli była tylko jedna linia z węglowodanami i insuliną, dodaj też ponownie ilość insuliny. Pamiętaj, aby ustawić poprawny czas zdarzenia i sprawdzić **IOB** na ekranie głównym po potwierdzeniu nowego wpisu.

