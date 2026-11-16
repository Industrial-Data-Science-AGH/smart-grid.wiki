# RL2Grid: lista błędów

Kod z `github.com/emarche/RL2Grid`, commit `6cd81a1`. Numery 1–22 odpowiadają poprawkom w łatkach.  
* **Łatka 1** = poprawki podstawowe  
* **Łatka 2** = ulepszenia  

---

## Błędy naprawione

### Algorytmy

| # | Gdzie | Błąd | Skutek | Łatka |
| :--- | :--- | :--- | :--- | :---: |
| **1** | SAC, TD3 | Warstwy ukryte w zwykłej liście | Nigdy się nie uczą i nie zapisują się do checkpointu | 1 |
| **2** | SAC | `tanh` nadpisuje wartość potrzebną dalej | Błędny logarytm prawdopodobieństwa akcji | 1 |
| **3** | PPO, LagrPPO | Akcje ciągłe rzutowane na liczby całkowite | Błędny iloraz prawdopodobieństw | 1 |
| **4** | PPO, LagrPPO | Odchylenie standardowe nie trafia do optymalizatora | Rozrzut akcji nigdy nie maleje | 1 |
| **14** | PPO, LagrPPO | Akcje ciągłe nieprzycinane do zakresu | Ok. 99,8% akcji odrzuconych przez sieć | 1 |
| **15** | TD3 | Pętla nie dzieli budżetu przez liczbę środowisk | $n$ razy więcej kroków niż zadano | 1 |
| **16** | SAC dyskretny | Ujemny cel entropii; ewaluacja losuje akcję | Brak eksploracji; zaszumiona ewaluacja | 1 |
| **22** | SAC, TD3 | Aktor odwołuje się do zmiennej z pętli | Awaria przy jednej warstwie ukrytej | 2 |

### Heurystyki

| # | Gdzie | Błąd | Skutek | Łatka |
| :--- | :--- | :--- | :--- | :---: |
| **5** | `heuristic.py` | Nagrody z kroków automatycznych odrzucane | Agent nie widzi skutków swoich decyzji | 1 |
| **6** | `heuristic.py` | Reset zakłada, że heurystyka zawsze coś zwróci | Awaria lub błędny stan po resecie | 1 |
| **21** | `heuristic.py` | Cofanie szyn myli wartości z indeksami stacji | Cofa złe stacje, także te w blokadzie | 1 |
| **11** | wszystkie algorytmy | Brak dyskonta $\gamma^{n}$ dla $n$ kroków heurystyki | Zawyżona wartość przyszłych stanów | 2 |

### Ograniczenia

| # | Gdzie | Błąd | Skutek | Łatka |
| :--- | :--- | :--- | :--- | :---: |
| **8** | `cmdp.py` | Koszt awarii naliczany przy każdym końcu epizodu | Udany epizod też kosztuje 1 | 1 |
| **9** | `cmdp.py` | Koszt przeciążeń liczy linie w konserwacji i zaatakowane | Agent karany za rzeczy poza jego kontrolą | 1 |
| **10** | `env/utils.py` | Koszt naliczany pod heurystyką, nie nad nią | Koszt z kroków heurystyki ginie lub jest źle przypisany | 1 |

### Ewaluacja

| # | Gdzie | Błąd | Skutek | Łatka |
| :--- | :--- | :--- | :--- | :---: |
| **7** | `eval.py` | Z heurystyką sumuje wartości już skumulowane | Zawyżone zwroty | 1 |
| **12** | `eval.py` | Świeże statystyki normalizacji zamiast treningowych | Agent testowany na innych danych wejściowych | 1 |
| **20** | `eval.py` | Brak przeniesienia akcji z GPU | Awaria ewaluacji na GPU (niesprawdzone) | 1 |
| **13** | `eval.py` | Scenariusze zakończone przez samą heurystykę pomijane | Zawyżone przeżycie | 2 |

### Wznawianie treningu

| # | Gdzie | Błąd | Skutek | Łatka |
| :--- | :--- | :--- | :--- | :---: |
| **17** | SAC | Temperatura startuje od nowa | Utrata nastrojonej wartości | 2 |
| **18** | LagrPPO | Optymalizator aktualizuje starą kopię mnożnika | Mnożnik zamrożony po wznowieniu | 2 |
| **19** | `checkpoint.py` | Wczytywanie niezgodne z nowym PyTorchem | Wznowienie kończy się błędem | 2 |

---

## Znane, ale nienaprawione

* **TD3, harmonogram aktualizacji:** Jedna aktualizacja na 100 kroków; TD3 się nie uczy. Ze standardowym harmonogramem cztery przebiegi dały średnio 18,2% przeżycia wobec 1,4%.
* **`--n1-reward`:** Opcja wpływa tylko na zapis do logów, nie na nagrodę.
* **Wznowienie gubi dane:** Bufor doświadczeń i statystyki normalizacji nie są zapisywane.
* **PPO ciągły, start:** Rozrzut 1 na zakresie od 0 do 1, więc na początku akcje są prawie losowe.
* **Koszt w krokach automatycznych:** Nie jest mierzony w czasie działania heurystyki.
* **Normalizacja osobna dla każdego środowiska:** Każde ma własne statystyki, a ewaluacja bierze je z pierwszego.
* **Reset z heurystyką:** Może trwać bardzo długo, bo heurystyka potrafi przejść tysiące kroków.
* **Brak podziału scenariuszy:** Ewaluacja używa tej samej puli co trening.
* **`main.py` na Windowsie:** Nie uruchamia się; testy szły przez skrypt zastępczy.

---

## Zostawione celowo

Rozbieżności między kodem a artykułem, przy których kod pozostał wzorcem:
* wagi nagród i składnik za przeżycie;
* ograniczenie w LagrPPO liczone jako koszt z ostatnich 8000 przejść, nie na epizod;
* wartości progów.

---

## Historyczny

* **LagrPPO, czerwiec 2025:** Odwrócony znak przy składniku kosztu, przez co agent zwiększał koszt zamiast go zmniejszać. W obecnej wersji repozytorium jest to już poprawione przez autorów.

---

## Dowody

* **Skrypt testowy:** 35 z 35 błędów odtworzonych na oryginale, 1 z 35 po pełnej łatce (błąd historyczny).
* **Trening (100 000 kroków, sieć `bus14`, 3 ziarna):** Średnie przeżycie w drugiej połowie treningu (oryginał wobec łatki):
  * PPO redispatch: **8,7%** vs **25,4%**
  * SAC redispatch: **2,6%** vs **25,5%**
  * SAC topologia: **0,3%** vs **14,1%**
  * TD3 redispatch: **1,0%** vs **1,7%**
  * *Bez żadnych akcji (do-nothing):* **16,56%**
* **Ograniczenia testów:** Jedna sieć, od 1 do 10% domyślnego budżetu, ewaluacje po 3 epizody. Poprawka 9 sprawdzona tylko na atrapie, poprawka 20 wcale.