# ☀️ Czy farma fotowoltaiczna się opłaca? Analiza inwestycji w Excelu

Projekt analityczny (controlling strategiczny): ocena opłacalności budowy własnej farmy fotowoltaicznej przez średniej wielkości firmę produkcyjną. Model w Excelu sprawdza, **czy inwestycja zwróci się w 15 lat** i **co najbardziej wpływa na wynik**.


## 📌 O projekcie

**Case study:** fikcyjna spółka „Pol-Met S.A." (przemysł metalurgiczny, duże zużycie energii) musi do 2027 r. zapewnić, że co najmniej 30% zużywanej energii pochodzi z OZE. Inaczej straci kluczowego klienta. Zarząd rozważa budowę własnej farmy fotowoltaicznej o mocy 1 MWp.

**Pytanie decyzyjne:** czy warto inwestować w farmę, a jeśli tak, to na jakich warunkach?

## 🔍 Co zawiera analiza

1. **Model finansowy na 15 lat** (przepływy pieniężne, dyskontowanie, NPV).
2. **Analiza scenariuszowa cen energii:** pesymistyczny, bazowy i optymistyczny, z prawdopodobieństwami i wartością oczekiwaną (EV). Scenariusze oparto na historycznych cenach z lat 2022–2025.
3. **Wariant podstawowy vs. alternatywa:** inwestycja bez dotacji kontra inwestycja z dotacją 40% i zmienioną strukturą wykorzystania energii (90% zużywa sama firma).
4. **Analiza wrażliwości NPV** względem trzech czynników: ceny energii, autokonsumpcji i wysokości dotacji.
5. **Wnioski i rekomendacja** dla zarządu.

## 📊 Najważniejsze wyniki

| | Wariant podstawowy (bez dotacji, 30% autokonsumpcji) | Alternatywa (dotacja 40%, 90% autokonsumpcji) |
|---|---|---|
| Nakład inwestycyjny | 3,5 mln zł | 2,1 mln zł |
| NPV, scenariusz bazowy | −354 tys. zł | +3,28 mln zł |
| NPV, scenariusz pesymistyczny | −934 tys. zł | +3,20 mln zł |
| NPV, scenariusz optymistyczny | +805 tys. zł | +3,45 mln zł |
| **Wartość oczekiwana (EV)** | **−383 tys. zł** | **+3,28 mln zł** |

**Co z tego wynika:**

- Przy pierwotnych założeniach inwestycja jest nieopłacalna: większość energii jest sprzedawana do sieci po ok. 300 zł/MWh, choć firma kupuje ją po 750 zł/MWh.
- **Najważniejszy jest udział energii zużywanej przez samą firmę (autokonsumpcja).** Przy cenie sprzedaży 300 zł/MWh inwestycja bez dotacji zaczyna się opłacać od autokonsumpcji ok. 40%.
- Wysoka autokonsumpcja chroni też przed spadkiem cen: przy 90% NPV jest dodatnie nawet przy cenie sprzedaży 100 zł/MWh.
- Dotacja jest dodatkowym zabezpieczeniem. Im niższa autokonsumpcja, tym wyższa dotacja jest potrzebna (ok. 31% przy 10%, ok. 21% przy 20%, ok. 10% przy 30%; od 40% autokonsumpcji projekt jest opłacalny nawet przy dotacji 5%).

> Rekomendacja: zadbać o autokonsumpcję co najmniej na poziomie ok. 40% (docelowo więcej, np. przez synchronizację procesów produkcyjnych z godzinami pracy farmy lub magazyn energii), a o dotację starać się jako dodatkowy bufor bezpieczeństwa.

## 🗂️ Struktura pliku Excel

| Arkusz | Zawartość |
|---|---|
| `case_study` | Opis problemu biznesowego |
| `ceny_energii` | Historyczne ceny energii (2022–2025), scenariusze cenowe i ich prawdopodobieństwa |
| `dane_techniczne_inwestycji` | Założenia: kosztorys, moc, produkcja energii, koszty operacyjne, WACC |
| `przepływy_pieniężne` | Przepływy pieniężne i DCF dla 3 scenariuszy (wariant podstawowy) |
| `npv_komentarz` | NPV, wartość oczekiwana i komentarz do wariantu podstawowego |
| `alternatywa` | Wariant z dotacją i wyższą autokonsumpcją, wyniki i wnioski |
| `analiza_wrazliwosci` | Tabele NPV: cena × autokonsumpcja oraz dotacja × autokonsumpcja |

## ⚙️ Kluczowe założenia

| Parametr | Wartość |
|---|---|
| Moc instalacji | 1 MWp (produkcja ok. 1000 MWh rocznie) |
| Okres analizy | 15 lat |
| Spadek sprawności paneli | 0,5% rocznie |
| Cena zakupu energii przez firmę | 750 zł/MWh |
| Ceny sprzedaży energii | 200 / 300 / 500 zł/MWh (prawdopodobieństwa 35% / 50% / 15%) |
| Koszty operacyjne | 50 tys. zł rocznie, wzrost o 1% rocznie |
| Stopa dyskontowa (WACC) | 8% |
| Nakład bazowy | 3,5 mln zł (bez dotacji) |

## ⚠️ Ograniczenia modelu

Model posiada uproszczone założenia, nie uwzględnia m.in.:
- podatków i amortyzacji,
- wymiany inwertera w trakcie eksploatacji,
- zmian ceny zakupu energii w czasie,
- sezonowości produkcji (stąd wysoka autokonsumpcja jest założeniem, a nie wynikiem modelu).

Dane o cenach energii pochodzą z serwisu PSE ([rynkowa miesięczna cena energii elektrycznej](https://www.pse.pl/oire/rcem-rynkowa-miesieczna-cena-energii-elektrycznej)). Spółka „Pol-Met S.A." jest fikcyjna.

## 💡 Czego dotyczy projekt (umiejętności)

Modelowanie finansowe w Excelu, ocena opłacalności inwestycji (NPV), analiza scenariuszowa i wrażliwości, przekładanie liczb na rekomendację biznesową.
