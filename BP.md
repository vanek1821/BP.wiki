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
# 26.říjen
Struktura zvolená pro rozřazení featur se zatím zdá vhodná. Snažím se z podřádků vytáhnout názvy featur, které patří k nadřazené featuře.
# 29. říjen
Řeším s Němci licenci pro Pure::Variants. Licence by měla být k dispozici, ale je třeba kontaktovat Michaela Wolffa o jejím poskytnutí. Nedaří se mi vyparsovat názvy podřazených featur
# 31. říjen
Pro jednodušší rozparsování podŕazených featur si přidávám všechny podŕazené textové řádky jako list stringů ke každé předem nalezené featuře
# 2. listopad
Nalezl jsem problém, kde v gramatice nejsou všechny featury popsány stejně. Některé začínají malými, některé velkými písmeny, některé mají před sebou značení, zda jsou povinné, nejsou povinné apod. Tyto příznaky bude v budoucnu potřeba řešit s Danem, kvůli typu featury.
# 5. listopad
Nedaří se mi vyparsovat
# 7. listopad
Nedaří se mi vyparsovat
# 9. listopad
Zkouším splitovat řetězce na základě konkrétních znaků a vytáhnout název featury. Featura se zdá být jako první alfanumerický název v řetězci. Tyto featury budu přidávat do hashmapy, pokud v ní ještě nejsou.
# 16. listopad
Sehnal jsem Wolffa. PV je k dispozici v eclipse bundelu ProgrammingPV, licence ale není součástí. Některé by měl mít Tobias Dentler. Kontaktuji ho.
# 19. listopad
Na dobu vypracování BP jsem dostal licenci na Pure::Variants. Zkusil jsem spustit a vytvořit projekt, vše se zdá v pořádku. Až bude potřeba, zjistím, v jakém formátu naimportuji do PV svůj feature strom. 
Podařilo se mi vyparsovat názvy featur do struktury. Při přidávání do hashmapy však aplikace padá na ConcurrentModificationException, když přidávám featury, které ještě v hashmapě nejsou při jejím iterování. Nelze iterovat přes mapu a zároveň do ní něco přidávat.
# 21. listopad
Soubor přestávám číst stylem - 1. průchod načtení hlavních featur, 2. průchod přidávání vedlejších featur na hlavní featury... Načítám řádek po řádku a ze všech vytvářím featury a přidávám do hashmapy pokud ještě v hashmapě nejsou.. Narážím na problém s mezerami, před názvy některých featur. Při druhém čtení featury přidávám jako potomky a rodiče. Zdá se funkční. Bude potřeba kontrola
# 23. listopad
Procházím kód a snažím se ho zjednodušit a zpřehlednít. Dělení a osekání řetězců rozděluji do metod a snažím se zbavit duplicitního kódu. Snažím se "lidsky" zkontrolovat, zda všechny featury a subfeatury jsou tam kde mají být a skutečně existují. Bude potřeba se sejít s Danem a vyřešit závislosti featur na základě znaků před nimi a za nimi. Bude je potřeba také vyparsovat a přidat featurám příznaky.
# 7. Prosince
Dnes si začínám připravovat první dva body vypracování PRJ5 dle zadání své BP. Budou to body o seznámení a analýze. 
