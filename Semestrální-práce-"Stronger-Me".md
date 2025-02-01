# Semestrální práce – fitness aplikace: „Stronger Me“

Aplikace slouží uživateli k započetí jeho/jí fitness cesty. Každý den si uživatel zvolí obtížnost cvičení podle které se mu náhodně vygeneruje plán cviků na daný den. V průběhu cvičení si uživatel pomocí checkboxů zaznamenává které cviky již splnil, jakmile splní všechny cviky může stisknout tlačítko „Splněno“ a tím si progress uložit do kalendáře. V případě nesplnění všech cviků stiskne tlačítko „Nesplněno“ což se také propíše do kalendáře. 
Má aplikace má pomoct začátečníkům ve fitness světě se cvičením a zároveň i přípravou na případný přesun do velkých posiloven.

## MainActivity
Tato aktivita slouží jako úvodní obrazovka aplikace StrongerMe. Obsahuje uvítací zprávu a tlačítko pro přechod do hlavní funkční části aplikace – kalendáře.
### Layout activity_main.xml
Layout je definován pomocí RelativeLayout, což umožňuje umístění prvků relativně vůči sobě.
- ImageView (strongImage) – Zobrazuje obrázek aplikace (strong.png), umístěný na střed obrazovky.
- TextView (welcomeText) – Uvítací text "Vítejte v StrongerMe!", 
- Button (btnStart) – Tlačítko s textem "Začněte svoji proměnu!", 
### Funkcionalita v MainActivity
1.	Inicializace layoutu
- Po spuštění aplikace se nastaví obsah obrazovky na activity_main.xml.
2.	Nastavení posluchače pro tlačítko
- btnStart je získáno pomocí findViewById a nastavuje se mu setOnClickListener(), který:
- Vytvoří Intent pro přechod do CalendarActivity.
Po kliknutí na tlačítko se uživatel dostane do hlavní části aplikace – kalendáře.
## CalendarActivity
Tato aktivita slouží jako hlavní rozcestník aplikace StrongerMe, kde uživatel může sledovat svůj tréninkový plán a zaznamenávat svůj pokrok. Umožňuje:
- Kontrolu, zda bylo cvičení pro daný den splněno a sledování stavu předchozích dnů
- Zahájení cvičení.
- Zobrazení uživatelských informací.

### Layout activity_calendar.xml
Layout je definován pomocí RelativeLayout a obsahuje následující prvky:
- CalendarView (calendarView) – Zobrazuje kalendář, ve kterém uživatel vidí svůj progress
- TextView (statusTextView) – Zobrazuje stav cvičení pro vybraný den (Splněno/Nesplněno).
- Button (btnStartExercise) – Tlačítko pro zahájení cvičení, umístěné pod kalendářem.
- Button (btnShowUserInfo) – Tlačítko v pravém horním rohu pro zobrazení uživatelských informací formou popup menu.

Funkcionalita v CalendarActivity
Kontrola registrace
1.	Z SharedPreferences se ověří, zda je uživatel registrovaný (isRegistered).
- Pokud není, je přesměrován do RegistrationActivity.
Interakce s kalendářem
- Po kliknutí na datum v kalendáři se zavolá metoda loadExerciseStatus(), která zjistí, zda bylo cvičení pro daný den splněno.
Spuštění cvičení
- Po stisknutí btnStartExercise se uživatel přesměruje do DifficultySelectionActivity, kde si vybírá obtížnost tréninku.
Zobrazení uživatelských informací
- Po kliknutí na btnShowUserInfo se zobrazí popup menu s informacemi o uživateli (jméno, věk, výška, váha).
- Hodnoty jsou načteny ze SharedPreferences.
Práce s databází
- loadExerciseStatus(date, statusTextView) pracuje s Room databází (AppDatabase).
- Zjišťuje stav cvičení pro vybrané datum a aktualizuje zobrazený text.
- Používá Coroutines pro asynchronní načítání dat.

## RegistrationActivity
Tato aktivita slouží k registraci nového uživatele v aplikaci StrongerMe. Uživatel zde vyplní své údaje, které se uloží do SharedPreferences pro pozdější použití v aplikaci. Po registraci je přesměrován do kalendáře.

### Layout activity_registration.xml
Rozložení je vytvořeno pomocí LinearLayout s vertikální orientací a obsahuje:
- TextView – Nadpis "Registrace uživatele".
- Čtyři EditText pole – Pro zadání jména, věku, výšky a váhy.
- Button (btnRegister) – Tlačítko pro potvrzení registrace.

Funkcionalita v RegistrationActivity
1. Načtení prvků a naslouchání na tlačítko registrace
- Po spuštění aktivity se inicializují EditText pole a tlačítko btnRegister.
- Po kliknutí na tlačítko se převezmou hodnoty zadané uživatelem.
2. Kontrola správnosti vstupu
- Pokud některé pole chybí, zobrazí se Toast s upozorněním "Vyplň všechna pole".
- age, height a weight se parsují na číselné hodnoty (toIntOrNull(), toFloatOrNull()) pro zajištění správného formátu.
3. Uložení údajů do SharedPreferences
- Po úspěšném zadání dat se informace uloží do lokální paměti zařízení (SharedPreferences).
- Uložené údaje:
  - Jméno (name), Věk (age), Výška (height), Váha (weight)
  - Příznak, že uživatel je registrován (isRegistered = true)
4. Přesměrování do kalendáře
- Po registraci je uživatel přesměrován do CalendarActivity, kde může zahájit své cvičení
- Aktivita RegistrationActivity je ukončena metodou finish(), aby se uživatel nemohl vrátit zpět.

## DifficultySelectionActivity
Tato aktivita umožňuje uživateli vybrat úroveň obtížnosti cvičení – Lehká, Střední nebo Těžká. Po výběru se obtížnost uloží do SharedPreferences a uživatel je přesměrován na plán cvičení (ExercisePlanActivity).

### Layout activity_difficulty_selection.xml
Rozložení využívá ConstraintLayout a obsahuje:
- TextView – Nadpis "Vyberte úroveň cvičení".
- Tři tlačítka (Button) pro výběr obtížnosti:
  - Lehká (Easy)
  - Střední (Medium)  - Těžká (Hard)

Funkcionalita v DifficultySelectionActivity
1. Načtení prvků a naslouchání na tlačítka
- Po spuštění se inicializují tlačítka btnEasy, btnMedium a btnHard.
- Každé tlačítko má onClickListener, který zavolá metodu navigateToExercisePlan(difficulty).
2. Navigace do ExercisePlanActivity
- Metoda navigateToExercisePlan(difficulty):
  - Uloží vybranou obtížnost do SharedPreferences (saveDifficulty(difficulty)).
  - Vytvoří Intent a předá vybranou obtížnost do ExercisePlanActivity.
  - Spustí novou aktivitu a ukončí tuto (finish()).
3. Uložení obtížnosti do SharedPreferences
- Metoda saveDifficulty(difficulty) uloží hodnotu do UserPrefs, aby si ji aplikace pamatovala i po zavření.

## ExercisePlanActivity
Tato aktivita zobrazuje cvičební plán na základě vybrané obtížnosti (Lehká, Střední, Těžká) a umožňuje uživateli označit cvičení jako Splněno nebo Nesplněno. Výsledek je následně uložen do lokální databáze (Room) a uživatel je přesměrován do kalendáře (CalendarActivity), kde může vidět svůj pokrok.

### Layout activity_exercise_plan.xml
Rozložení využívá ScrollView a obsahuje:
1.	TextView – Nadpis "Plán cvičení".
2.	RecyclerView – Dynamický seznam cviků.
3.	Dvě tlačítka (Button):
  - 🟥 Nesplněno (červená)
  - 🟩 Splněno (zelená)

Funkcionalita v ExercisePlanActivity
1. Načtení a zobrazení cviků
- Načte se obtížnost z předchozí aktivity (DifficultySelectionActivity).
- Na základě obtížnosti se zavolá getExercisesForDifficulty(difficulty), která náhodně vybere cviky pro danou úroveň.
- RecyclerView zobrazí seznam cviků pomocí ExerciseAdapter.
2. Povolení tlačítka "Splněno" pouze po zaškrtnutí všech cviků
- Adaptér předává callback, který kontroluje, zda jsou všechny cviky označené jako dokončené.
- Pokud všechny cviky splněny, tlačítko "Splněno" se aktivuje (barva se změní na zelenou).
3. Uložení výsledku do databáze (Room)
- Po kliknutí na tlačítko "Splněno" nebo "Nesplněno" se:
  - Získá aktuální datum (getCurrentDate()).
  - Zapíše do databáze (setExerciseStatus(status)):
    - Pokud existuje záznam pro daný den, aktualizuje se.
    - Pokud neexistuje, vytvoří se nový záznam.  
  - Uživatel je přesměrován do kalendáře (CalendarActivity).

Generování cviků pro různé úrovně obtížnosti
- Lehká obtížnost: 3 náhodné cviky.
- Střední obtížnost: 6 náhodných cviků.
- Těžká obtížnost: 9 náhodných cviků.
- Metoda getExercisesForDifficulty(difficulty) náhodně zamíchá cviky a vybere potřebný počet.

## ExerciseAdapter.kt
Tento RecyclerView adaptér slouží k zobrazení seznamu cviků v ExercisePlanActivity.

Hlavní funkcionalita
1.	Vytvoření položky seznamu (onCreateViewHolder)
  - Načte se layout item_exercise.xml.
2.	Naplnění dat (onBindViewHolder)
  - Každý cvik zobrazí název a popis.
  - Checkbox umožňuje označit cvik jako splněný.
3.	Správa zaškrtnutých položek
  - BooleanArray checkedExercises sleduje stav checkboxů.
  - Callback onExerciseChecked informuje aktivitu, zda jsou všechny cviky splněny.

Jak funguje povolení tlačítka "Splněno"
- Pokud uživatel zaškrtne všechny cviky, zavolá se onExerciseChecked(true).
- Pokud alespoň jeden cvik není označen, zavolá se onExerciseChecked(false).
- ExercisePlanActivity podle toho aktivuje nebo deaktivuje tlačítko "Splněno".

### Item_exercise.xml
Tento lineární layout soubor definuje vzhled a strukturu jednotlivé položky v seznamu cvičení v aplikaci StrongerMe.
- Zobrazuje název a popis cviku
CheckBox (zaškrtávací políčko):
- Zaškrtávací políčko umožňuje uživateli označit cvičení jako dokončené. Toto je klíčová interakce pro označení stavu cvičení v aplikaci.

## Exercise.kt
Tento soubor obsahuje třídu Exercise, která představuje cvičení v aplikaci StrongerMe. Třída definuje vlastnosti cvičení, které jsou důležité pro sledování pokroku uživatele a pro zobrazení informací o cvičení v aplikaci.
Struktura třídy a její vlastnosti:
- name (String):
  - Tato vlastnost uchovává název cvičení
  - Zobrazuje se v uživatelském rozhraní, kde uživatelé vidí, jaké cviky mají vykonat.
- description (String):
  - Popis cvičení, který poskytuje konkrétní instrukce pro vykonání cvičení
- sets (Int):
  - Počet sérií, označuje kolikrát mají zadaný cvik vykonat.
- isCompleted (Boolean, default: false):
  - Tato vlastnost sleduje, zda bylo cvičení dokončeno. Výchozí hodnota je false, což znamená, že cvičení ještě nebylo splněno.
  - Tato hodnota se používá v aplikaci pro zobrazení stavu cvičení, kde zaškrtávací políčko může být označeno nebo neoznačeno.
  - Tato proměnná je dynamická a její hodnota se může měnit v závislosti na interakci uživatele s aplikací.


### user_info_menu.xml
Tento layout soubor definuje vzhled a strukturu uživatelského rozhraní pro pop up menu, které zobrazuje informace o uživatelském profilu v aplikaci StrongerMe. Tento menu umožňuje uživatelům zobrazit základní osobní údaje jako je jméno, věk, výška a váha, které se načítají ze Shared Preferences z RegistrationActivity.
Struktura layoutu:
- TextViews pro uživatelské informace:
  - Každý TextView zobrazuje jiný údaj o uživatelském profilu. Je použit pro zobrazení textu a každé zobrazení má specifickou informaci (jméno, věk, výška, váha).
  - Jméno (tvName):
    - Zobrazuje Jméno, které uživatel zadal při registraci
  - Věk (tvAge):
    - Zobrazuje Věk, který uživatel zadal při registraci
  - Výška (tvHeight):
    - Zobrazuje Výšku, kterou uživatel zadal při registraci
  - Váha (tvWeight):
    - Zobrazuje Váhu, kterou uživatel zadal při registraci

## AppDatabase.kt
Tato třída představuje databázi aplikace StrongerMe, která je implementována pomocí knihovny Room. Room poskytuje abstrakci nad SQLite databází a umožňuje snadné a efektivní manipulace s databázovými entitami a jejich dotazy.
Popis třídy:
1.	@Database Anotace:
- Tato anotace označuje třídu jako databázi Room.
- entities = [ExerciseStatus::class] specifikuje, že entita ExerciseStatus bude součástí databáze. To znamená, že databáze bude obsahovat tabulku odpovídající této entitě.
2.	Abstract třída AppDatabase:
- AppDatabase dědí od třídy RoomDatabase, která poskytuje základní funkce pro práci s databází.
- Tato třída je abstraktní, což znamená, že nemůže být přímo instanciována, ale Room ji využívá k vytvoření databázového objektu.
3.	exerciseStatusDao():
- Tato abstraktní metoda poskytuje přístup k DAO (Data Access Object), což je rozhraní pro operace s databází. DAO umožňuje vykonávat dotazy, vkládání, aktualizace a mazání záznamů v databázi. V tomto případě je použito DAO pro ExerciseStatus.
4.	Singleton Pattern (companion object):
- INSTANCE: Tento objekt drží jedinečnou instanci databáze, aby nedocházelo k vytváření více instancí databáze, což by bylo neefektivní a mohlo by způsobit problémy.
- getDatabase(context: Context): Tato funkce poskytuje způsob, jak získat instanci databáze. Pokud instance ještě neexistuje, vytvoří ji synchronizovaným způsobem pomocí Room.databaseBuilder(). To zajistí, že databáze je inicializována pouze jednou během životního cyklu aplikace.
5.	Room.databaseBuilder():
- Tato metoda slouží k vytvoření databáze pomocí Room. Parametry:
  - context.applicationContext: Používá se aplikace kontext, aby se zajistilo, že databáze bude správně propojena s aplikací a bude přežít cyklus životnosti aktivity nebo fragmentu.
  - AppDatabase::class.java: Tento parametr určuje, jaká třída bude sloužit jako databázová třída.
  - "exercise_database": Tento název určuje soubor, do kterého bude databáze uložena. Tento soubor bude umístěn ve složce aplikace, která je určena pro databáze.

## ExerciseStatus.kt
Tato třída představuje entitu pro databázi, která se používá k ukládání stavu cvičení v aplikaci. Používá se s knihovnou Room a označuje záznamy v tabulce exercise_status.
Popis třídy:
1.	@Entity Anotace:
- Tato anotace označuje třídu jako entitu, což znamená, že bude reprezentovat řádek v databázové tabulce.
- tableName = "exercise_status" specifikuje název tabulky v databázi, která bude obsahovat tuto entitu. V tomto případě se bude tabulka jmenovat exercise_status.
2.	ExerciseStatus Datová třída:
- Třída ExerciseStatus je datová třída (data class), což znamená, že poskytuje automatické generování metod. 
- Atributy třídy:
  - id: Long = 0:
  - Toto je primární klíč tabulky. @PrimaryKey(autoGenerate = true) znamená, že hodnota id bude automaticky generována při vložení nového záznamu. Tento klíč je unikátní pro každý záznam a slouží k identifikaci jednotlivých stavů cvičení.
  - date: String:
  - Tato hodnota uchovává datum, kdy bylo cvičení provedeno. 
  - isCompleted: Boolean:
  - Tato hodnota označuje, zda bylo cvičení dokončeno. 
3.	Room a SQLite:
  - Tato třída bude Room automaticky přemapovávat na tabulku v SQLite databázi, přičemž každý objekt ExerciseStatus bude odpovídat jednomu řádku v tabulce exercise_status.
- Room použije hodnoty těchto atributů k vyplnění sloupců tabulky. Například:
  - id bude odpovídat primárnímu klíči.
  - date bude odpovídat sloupci, který ukládá datum cvičení.
  - isCompleted bude odpovídat sloupci, který ukládá stav dokončení cvičení.

## ExerciseStatusDao.kt
Tento soubor obsahuje Data Access Object (DAO) třídu pro práci s tabulkou exercise_status v databázi pomocí knihovny Room. DAO poskytuje rozhraní pro provádění databázových operací, jako je vkládání, aktualizace a čtení dat.
Popis třídy:
1.	@Dao Anotace:
- Anotace @Dao označuje tuto třídu jako Data Access Object (DAO) pro přístup k databázi. DAO třída obsahuje metody pro provádění operací s databází a komunikaci s tabulkami definovanými v entitách, v tomto případě s tabulkou exercise_status.
2.	Metody DAO:
- insertOrUpdate(exerciseStatus: ExerciseStatus):
  - Tato metoda provádí vložení nebo aktualizaci záznamu do tabulky exercise_status.
  - onConflict = OnConflictStrategy.REPLACE znamená, že pokud již existuje záznam se stejným primárním klíčem (ID), bude tento záznam nahrazen novým záznamem.
  - suspend označuje, že tato metoda je asynchronní a musí být volána v rámci korutiny nebo jiného asynchronního mechanismu.
- getStatusByDate(date: String): ExerciseStatus?:
  - Tato metoda slouží k načtení stavu cvičení na základě data.
  - Pomocí @Query definujeme SQL dotaz, který hledá záznamy v tabulce exercise_status podle zadaného data (WHERE date = :date).
  - Metoda vrací ExerciseStatus? (možná hodnota), což znamená, že pokud záznam pro dané datum existuje, vrátí ho. Pokud ne, vrátí null.
  - Tato metoda je také asynchronní a je určena k použití s korutinami.
- updateStatus(date: String, isCompleted: Boolean):
  - Tato metoda aktualizuje stav dokončení cvičení pro záznam s daným datem.
  - @Query definuje SQL příkaz pro aktualizaci sloupce isCompleted pro odpovídající záznam.
  - Při provádění této metody se v logu vypíše zpráva pro ladění (Log.d), která obsahuje datum a nový stav dokončení.
  - Tato metoda je asynchronní a bude provádět změny v databázi.
