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
Paleidus žaidimą matome žaidimo pradžios meniu, kur galima nueiti į lygių pasirinkimo meniu. Pačioj pradžioj žaidėjas galės tik žaisti pirmą lygį, tada parėjęs jį galės eiti į antrą ir t.t. Nuo pat pirmo lygio žaidėjas turi kolekcionuoti daiktus. Kiekvienas daikas yra skirtingas ir jų iš viso yra 9. Kiekvienas lygis turi tam tikrą kiekį daiktų, kurių surinkus žaidėjas negalės pereiti į tolimesnį lygį ir priėjęs lygio galą ir iškviečiamas finishline scriptas, kur gaus žinutę, kad dar nėra surinkti visi daiktai. Surinkti daiktai sudedami į inventorių, kurį žaidėjas gali atsidaryti ir uždaryti su M mygtuku. Visi daiktai yra prefabs, kurie užkraunami atskiroje inventoriaus scenoje ir kiekviename inventoriaus slote turi sau priklausančią vietą kurioje išsaugomi. Pati žaidėjo klasė išaugo duomenis apie paskutinę žaidėjo buvio vietą. Kiekviena skirtinga schema turi sau atitinkanti garso takelį kuris yra saugojamas atskiroje klasėje. Surinkus visus daiktus, grįžtama į levelio pasirinkimo sceną kur dabar gali būt matomas atrakintas naujas lygis. Praėjus visus lygius yra paleidžiama automatiškai sugeneruota animacija ir endingcutscene scriptas, kaip žaidėjo veikėjas gauna diplomą, baigia žaidimą. Kiekviename lygyje žaidėjas taip pat gali kalbėti su nežaidžiamaisiais veikėjais (NPC), kurių scripte yra nurodyti ju dialogo tekstai ir garso takeliai.

# Testavimas
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/HP/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/HP/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:186;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:center;
	vertical-align:middle;}
.xl64
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;}
.xl65
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	background:#E49EDD;
	mso-pattern:black none;}
.xl66
	{text-align:center;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
-->
</head>

<body link="#467886" vlink="#96607D">


NR | Veiksmas | Hipotezė | Rezultatas
-- | -- | -- | --
1 | Paspaudus   ant mygtuko su vienetu lygių pasirinkimo lange atsirandame pirmame lygyje   (Levelio pasirinkimo langas) | Pereinama   į pirmą lygį | Hipotezė   pasitvirtino
2 | Paspaudus   m klavišą atsidaro galerija (Kol esame lygyje langas) | Atsidaro   galerija | Hipotezė   pasitvirtino
3 | Papsaudus   m klavišą galerijoje žaidėjo veikėją gražiną į buvusę vietą lygyje(Galerijos   langas) | Užsidaro   galerija ir žaidėjas toje pačioje vietoje yra prieš atidarant galerija | Hipotezė   pasitvirtino
4 | Perėjąs   pirmą lygį atsirakina antras (Levelio pasirinkimo langas) | Kai   žaidėjas baigę pirmą lygį grižęs į lygių pasirinkimo meniu mato kad antras   lygis atrakintas | Hipotezė   pasitvirtino
5 | Paspaudus   mygtuką "Volume" nustatymuose garsas išsijungę  (Nustatymų langas) | Nėra   garso, kai paspaudžiamas mygtukas "Volume" nustatymuose | Hipotezė   pasitvirtino
6 | Keisti   rezoliucią  (Nustatymų langas) | Nustatymuose   galima keisti žaidimo rezoliuciją | Hipotezė   pasitvirtino
7 | Žaidimas   yra pabaigemas kai yra surinkti visi 9 kolekconuojami daiktai (Trečio lygio   langas) | Pasiekus   finišo liniją trečiame lygyje jei visi 9 kolekconuojami daiktai yra surinkti   paleidžiama pabaigos scena | Hipotezė   pasitvirtino



</body>

</html>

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

