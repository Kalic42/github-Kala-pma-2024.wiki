Základní Git příkazy:

git clone <HTTPS adresa>
git fetch
git branch
git push
git pull

Identifikace pro Git:
Ověření, jak je to nastaveno aktuálně:
git config user.name
git config user.email

Nastavení vaší identifikace pro commity na školních počítačích:
git config user.name "Jméno Příjmení"
git config user.email "jmeno.prijmeni@tul.cz"

Nastavení vaší identifikace pro commity pro počítače, které máte doma:
git config --global user.name "Jméno Příjmení"
git config --global user.email "jmeno.prijmeni@tul.cz"

Zrušení identifikace (platí jen pro aktuální projekt) 
git config --unset user.name
git config --unset user.email  

Zrušení identifikace  (platí pro všechny projekty na počítači ) 
git config --global --unset user.name
git config --global --unset user.email  

git config --global --replace-all user.name "Jméno Příjmení"
git config --global --replace-all user.email "jmeno.prijmeni@tul.cz"
