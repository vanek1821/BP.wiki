# start-22.říjen
Řešil jsem přístupy na VOBy, pročítal dokumentaci pluginu Pure::Variants, zběžně pročítal knížku o xTextu, nahlížel do kódu gramatiky. 
Stále čekám na vyjádření Wolffa ohledně vykazování hodin a licence na Pure::Variants
Do Pure::Variants se nahrává soubor csv se strukturou feature modelu, který se v PV zobrazí a umožní zaklikávání.
Bude potřeba s Danem projet výstup z mého parseru, jestli odpovídá skutečnosti a přidat na něj potřebné vlastnosti.
# 23.říjen
Začátek programování.
Vytvořil jsem jednoduchou třídu Feature, která má odkazy na své "děti a rodiče". Zatím cpu vše do listů a hashmap, ale pravděpodobně by to šlo jednodušeji.
Řeším problém s vytáhnutím správných řetězců ze souboru configurator.xtext. Řešením jsou regulární výrazy.
# 24.říjen
Pomocí regulárních výrazů jsem schopen z textu vytáhnout názvy featur, které začínám cpát do struktury. Zamyslím se, jestli je předpřipravená struktura vhodná.