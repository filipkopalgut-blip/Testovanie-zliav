Testovanie-zliav
Vývojová verzia 0.5. JavaScriptová záložka na funkčné testovanie zliav v e-shopoch. Z označených cien vypočíta úsporu a percento zľavy. Ak výber obsahuje aj percento uvedené obchodom, porovná ho s výsledkom po zaokrúhlení.
Spustenie
1. Otvor súbor [kontrola-zliav.js](./kontrola-zliav.js) a skopíruj celý kód vrátane úvodného javascript:.
2. V správcovi záložiek prehliadača vytvor záložku s názvom Zľava automaticky. Do poľa URL vlož skopírovaný kód a ulož ju.
3. Na stránke jedného produktu označ pôvodnú aj aktuálnu cenu vrátane meny. Ak chceš overiť aj uvedenú zľavu, zahrň do výberu jej percento.
4. Klikni na uloženú záložku. Výsledok sa zobrazí v okne. Pri automatickom výpočte skript považuje vyššiu cenu za pôvodnú. Pri spustení bez označenia môžeš ceny zadať ručne.
Príklady na otestovanie
Označený text	Očakávaný výsledok
69,90 € → 54,90 €	Úspora 15 €, zľava 21,46 %
41,00 € → 22,00 €, zľava 46 %	Úspora 19 €, zľava 46,34 %. Údaj 46 % po zaokrúhlení sedí.
80,00 € → 68,00 €, zľava 25 %	Úspora 12 €, zľava 15 %. Uvedená zľava nesedí.
