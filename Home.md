# Sveiki atvykę į žaidimo Student's Odyssey wiki!

![background1](https://github.com/user-attachments/assets/a793a7e7-9d13-4090-8727-99d717d62b2f)

# Trumpas žaidimo aprašymas
Student's Odyssey, tai 2D platformeris, kur per tris lygius turi surinkti 9 kolekconuojamus daiktus, kad pabaigtum žaidimą ir gautum bakalaurą. 

# Komandos nariai
Šio žaidimo autorės yra Kauno Technologijų Universiteto, Multimedijos technologijų, IFZ-3/1 studentės:
* Martyna Laptevaitė - programuotoja
* Ugnė Kaminskaitė - programuotoja, lygio dizainerė
* Emilija Obeleniūtė - garso dizainerė
* Aurentė Abromavičiūtė - lygio dizainerė

# Techninė užduotis
Žaidimui sukurti musų komanda nusprendė naudoti "Unity" žaidimų variklį. Nupiešti visus dizainus nusprendėme naudoti 2D pikselių piešimo programą "Asesprite". Muzikai ir garsams kurti naudojome "FL Studio".
Projekto valdymui ir komandos valdymui naudota buvo "Jira". Platforma "Discord" buvo naudoja bendravimui.

Kad pilnai atliktume projektą mums reikėjo, kad žaidime žaidėjas galėtų daryt:
* Judėti pirmyn atgal ir šokinėti
* Sukurti pagrindinio veikėjo dizainą
* Sukurti nežaidžiamų veikėjų dizainus
* Sukurti lygio dizainus
* Padaryti sistema, kuri seką ką žaidėjas surinko
* Ir t.t (visas atliktas užduotis galima rasti [čia](https://github.com/myunnal/studentsodyssey-/wiki/"Jira"-Sprintai-ir-užduotus))

# Architektūra
Paleidus žaidimą matome žaidimo pradžios meniu, kur galima nueiti į lygių pasirinkimo meniu. Pačioj pradžioj žaidėjas galės tik žaisti pirmą lygį, tada parėjęs jį galės eiti į antrą ir t.t. 

# Testavimas

# Vartotojo dokumentacija
Atsidarius žaidimą, matome pradinį ekraną.
![image](https://github.com/user-attachments/assets/5199efb5-4204-4e44-bd6f-9642a5e160ce)

Paspaudus krumpliaračio logotipą mus nuvedą į nustatymus kur galima keisti žaidimo rezoliuciją ir išjungti/įjungti garsą.
![image](https://github.com/user-attachments/assets/f1b3f6b2-241a-4c53-8f74-abfa327ebc3e)
Paspaudus ant "X" mygtuko išeiname iš nustatymo meniu.

Grįžus atgal į pradinį meniu ir paspaudus "Start" mygtuką mus nuvedą į lygių pasirinkimo meniu.
![image](https://github.com/user-attachments/assets/2c250a79-2597-4b6a-8504-a39726e95948)

Šiame lange galima bus:
* Grįžti į pradinį meniu
* Pasirinkti lygį ir pradėt žaisti

Iš pradžių bus galima tik žaisti pirmą lygį. Papsaudę ant vieneto busim nuvesti į pirmą lygį.
![image](https://github.com/user-attachments/assets/7cd0066b-cbe5-4cea-aa34-b1c278afac02)

Žaidėjas su savo veikėju gali:
* Judėti naudojant A ir D arba → ir ← klavišus
* Pašokti naudojant SPACE klavišą

Kažkiek paėjęs žaidėjas pamato kolekconuojamą daiktą ir jį paimą. Dar toliau paėjęs bendrabučio darbuotoją Laimą jį pasveikina atvykusį į bendrabutį ir paaiškina, kad paspaudus klavišą m galima atidaryti galerija ir pamatyti paimtą daiktą.
![image](https://github.com/user-attachments/assets/c87647d8-a5e6-4124-a0b4-a476c4f1fd23)
![image](https://github.com/user-attachments/assets/56782bc1-0bd6-4813-8b83-8cc682a0adae)

Dar kažkiek žaidėjas paeina ir baigę lygį. Žaidėjas yra perkeliamas vėl į lygių pasirinkimo langą, kur dabar mato, kad antras lygis atsirakino.
![image](https://github.com/user-attachments/assets/d7eb1336-71e4-4226-aeed-dd7cf17cf8e8)

Su ta pačia logika kaip ir pirmam lygyje yra žaidiami antras ir trečias lygis.

