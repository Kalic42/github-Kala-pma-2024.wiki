# Aplikace Rolnička

##  MainActivity
Tato aktivita představuje hlavní obrazovku aplikace, která umožňuje uživateli interagovat s rolničkou – při jejím stisknutí se přehraje zvuk a zobrazí animace.

### Layout – activity_main.xml
Rozložení této aktivity je definováno pomocí RelativeLayout, který umožňuje jednoduché zarovnání prvků na obrazovce. Obsahuje:

TextView (txtZavzniSi) – Slouží k zobrazení nadpisu "Zazvoň si na rolničku".
ImageButton (btnRolnicka) – Grafické tlačítko s obrázkem rolničky (@drawable/rolnicka) umožňuje interakci. Při kliknutí na něj se spustí animace a zvuk.

### Funkcionalita v MainActivity
V onCreate() se nastaví rozložení (setContentView(R.layout.activity_main)) a inicializují následující prvky:

Animace (scaleAnimation)
Je načtena z XML souboru R.anim.scale a použita k vizuálnímu efektu při kliknutí na rolničku.
Přehrávání zvuku (MediaPlayer)
Po kliknutí na tlačítko se přehraje zvuk (R.raw.rolnicka) a zároveň se spustí animace.
Po skončení zvuku se animace zastaví (clearAnimation()).

### Shrnutí funkcí
Kliknutím na rolničku se spustí zvuk a animace.
Po skončení zvuku se animace zastaví.
Aktivita poskytuje jednoduchou a poutavou interakci pro uživatele.


## Animace – scale.xml
Tento XML soubor definuje škálovací animaci (scale), která vizuálně zvětšuje a zmenšuje prvek, na který je aplikována.

Popis jednotlivých atributů
android:fromXScale/android:toYScale počáteční a maximální velikost obrázku.
android:repeatMode="reverse" – Animace se po dosažení maximální velikosti vrací zpět (plynule zmenšuje).
Použití v aplikaci

Tato animace se aplikuje na obrázek rolničky (btnRolnicka) v MainActivity. Když uživatel klikne na rolničku:
Spustí se zvuk (R.raw.rolnicka).
Rolnička se začne zvětšovat a zmenšovat díky této animaci.
Po skončení zvuku se animace zastaví (clearAnimation()).