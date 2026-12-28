# 3. Contracte și invarianți – TrustNet

Autor: Iorga Iustin Nicolae  
Discuție:  [Contracte și Invarianți — GitHub Discussions #6](https://github.com/Olympians-AMSS/TrustNet/discussions/6)
Status: In lucru

<!-- SINTEZA:START -->
## Contracte și Invarianți — TrustNet

- Eligibilitatea evaluărilor: doar participanții unui acord confirmat pot emite ratinguri, în termen de 24 de luni de la confirmarea acestuia.
- Integritatea acordurilor: fiecare participant își exprimă consimțământul printr-o semnătură criptografică distinctă, aplicată asupra acelorași date contractuale.
- Unicitatea ratingurilor: un evaluator poate avea un singur rating curent pentru un anumit utilizator și o anumită dimensiune de evaluare.
- Controlul evaluărilor: ratingurile pot fi modificate sau retrase doar cât timp dreptul de evaluare este valabil.
- Trasabilitatea modificărilor: versiunile anterioare ale ratingurilor sunt păstrate într-un istoric privat, cu posibilitatea restaurării în condițiile stabilite.
- Reguli de reputație: reputația este calculată pe baza medianei ratingurilor valide, cu pondere egală pentru fiecare evaluator distinct, fără a genera un scor global.
- Gestionarea excepțiilor: suspendarea, anularea acordurilor și invalidarea ratingurilor respectă reguli clare, pentru a proteja corectitudinea și integritatea sistemului.

<!-- SINTEZA:END -->

## Scop și delimitare 

Acest capitol definește condițiile pe care operațiile TrustNet trebuie să le respecte și proprietățile care trebuie să rămână adevărate pentru datele sistemului. Contractele descriu precondițiile și postcondițiile operațiilor, iar invarianții exprimă regulile permanente ale domeniului.

Analiza se bazează pe specificațiile funcționale și nefuncționale TrustNet și pe modelul domeniului. Nu descrie arhitectura componentelor, succesiunea interacțiunilor dintre acestea, diagrame de stări sau strategii de testare. Aceste aspecte sunt tratate în capitolele dedicate comportamentului și validării.


## Contractele operațiilor principale

În tabel, „actor” desemnează persoana, echipa, organizația sau agentul AI identificat în TrustNet. Un actor poate participa la acorduri și poate primi evaluări; emiterea evaluărilor este permisă numai actorilor cu identitate verificată, care nu sunt agenți AI.

| Operație | Precondiții | Postcondiții |
|---|---|---|
| **Propunerea unui acord** | Inițiatorul are un cont TrustNet. Sunt identificați participanții și dimensiunile evaluabile propuse. Competențele propuse există în catalogul aprobat. | Este creată o propunere de acord. Propunerea nu conferă încă drepturi de evaluare și nu justifică ratinguri. |
| **Confirmarea unui acord** | Toți participanții au acceptat aceleași date ale acordului. Fiecare confirmare este autentică și autorizată explicit. Semnăturile sunt asociate identităților TrustNet și amprentei documentului contractual. | Acordul este înregistrat ca acord confirmat. Participanții și competențele sale devin imuabile. Drepturile de evaluare sunt disponibile participanților eligibili pentru 24 de luni de la confirmare. |
| **Anularea unui acord** | Există un acord confirmat, iar toți participanții și-au exprimat acceptul pentru anulare. | Acordul este anulat, drepturile de evaluare aferente încetează, iar ratingurile justificate de acel acord sunt invalidate. Dacă există o versiune anterioară încă validă și susținută de un alt acord neanulat, aceasta poate redeveni curentă. |
| **Emiterea unui rating** | Evaluatorul este un actor cu identitate verificată și nu este agent AI. Evaluatorul și evaluatul sunt participanți distincți la același acord confirmat și neanulat. Dreptul de evaluare este încă valabil. Dimensiunea evaluată este permisă de acord, iar nota este un întreg între 1 și 10. | Ratingul este înregistrat și devine contribuția curentă a evaluatorului pentru perechea evaluator–evaluat și dimensiunea respectivă. Reputația agregată este actualizată. |
| **Modificarea unui rating** | Ratingul curent aparține evaluatorului autentificat, iar acesta deține încă un drept de evaluare valabil pentru operație. Noua valoare respectă intervalul 1–10 și dimensiunea este eligibilă. | Noua versiune înlocuiește ratingul curent. Modificarea este păstrată în istoricul privat, iar reputația este actualizată imediat. |
| **Retragerea unui rating** | Ratingul curent aparține evaluatorului, iar dreptul de evaluare este încă valabil. | Ratingul nu mai contribuie la reputația publică. Operația este păstrată în istoricul privat. |
| **Restaurarea unei versiuni anterioare** | Evaluatorul și-a recuperat accesul și versiunea aleasă este încă restaurabilă: nu a expirat și nu a fost invalidată definitiv. | Versiunea este restaurată printr-o operație nouă de audit. Data emiterii inițiale este păstrată, iar restaurarea nu prelungește perioada de relevanță a ratingului. |
| **Consultarea reputației publice** | Profilul actorului este activ. Consultarea folosește numai informațiile declarate publice. Nu este necesară autentificarea. | Sunt returnate, pentru fiecare dimensiune, mediana ratingurilor eligibile și numărul evaluatorilor distincți. Dacă nu există ratinguri eligibile, dimensiunea este afișată ca „Neevaluat”. Nu sunt expuse ratingurile individuale, identitatea evaluatorilor sau acordurile. |

### Precizări privind contractele

- Dreptul de evaluare durează **24 de luni de la confirmarea acordului**.
- Un rating este relevant timp de **24 de luni de la emitere**. Această perioadă este distinctă de durata dreptului de evaluare.
- Modificarea sau retragerea unui rating este permisă numai cât timp evaluatorul deține un drept de evaluare valabil.
- Anularea unui acord necesită unanimitatea participanților, inclusiv atunci când unul dintre conturi a devenit inaccesibil.
- Suspendarea unui acord sau a drepturilor din motive de securitate nu trebuie tratată automat ca anulare. Efectul suspendării unei chei compromise asupra ratingurilor existente necesită clarificare conform specificației.

## Invarianții domeniului

Invarianții de mai jos trebuie respectați de orice operație care modifică sau consultă datele TrustNet.

### Identitate și eligibilitate

1. **Identitatea actorului este distinctă de cont și de platforma externă.** Reputația aparține actorului TrustNet, nu contului unei platforme partenere.
2. **Autentificarea nu echivalează cu verificarea identității.** Numai actorii cu identitate verificată pot emite evaluări.
3. **Agenții AI nu emit evaluări.** Un agent AI poate avea identitate și reputație proprie și poate primi ratinguri, dar nu poate evalua, indiferent de statutul verificării.
4. **Autoevaluarea este interzisă.** Evaluatorul și evaluatul trebuie să fie actori diferiți.
5. **Expirarea sau revocarea verificării nu șterge automat ratingurile.** Ratingurile emise sunt excluse temporar din statistici și pot reveni după reverificare numai dacă sunt încă valabile. Ratingurile asociate unei fraude de identitate confirmate sunt invalidate definitiv.

### Acorduri

6. **Un acord este înregistrat numai după confirmarea autentică a tuturor participanților.**
7. **Acordul confirmat este imuabil.** Participanții și lista competențelor nu pot fi modificați după înregistrare.
8. **Anularea este unanimă.** Lipsa accesului unui participant nu elimină cerința acceptului său.
9. **Un acord justifică evaluări numai între participanții săi.** Un actor din afara acordului nu poate fi evaluat în baza acelui acord.
10. **O competență evaluată trebuie să fie permisă de acord.** Competențele specifice trebuie să fi fost aprobate și incluse înainte de semnare. Acordul existent nu poate fi modificat pentru a adăuga competențe.

### Evaluări și reputație

11. **Nota este un număr întreg între 1 și 10.**
12. **Există cel mult un rating curent pentru fiecare triplet evaluator–evaluat–dimensiune**, indiferent de câte acorduri există între cei doi actori.
13. **Un rating trebuie să aibă o justificare validă.** El trebuie să fie susținut de un acord aplicabil și neanulat, de eligibilitatea evaluatorului și de respectarea perioadelor de valabilitate.
14. **Un evaluator are pondere egală cu oricare alt evaluator.** Versiunile istorice ale ratingului aceluiași evaluator nu multiplică influența sa asupra reputației.
15. **Reputația publică este multidimensională.** Pentru fiecare caracteristică sau competență se publică mediana ratingurilor eligibile și numărul evaluatorilor distincți. Nu se calculează un scor general și nu se impune un prag minim.
16. **Datele individuale rămân private.** Ratingurile individuale, identitatea evaluatorilor și relațiile contractuale nu sunt publice; se publică numai informațiile prevăzute de specificație.
17. **O dimensiune fără ratinguri eligibile este „Neevaluat”, nu zero.**

### Integritate, istoric și acces

18. **Istoricul evaluărilor nu poate fi rescris de utilizatori.** Crearea, modificarea, retragerea și restaurarea sunt păstrate în istoricul privat, conform perioadei de retenție.
19. **Retrimiterea aceleiași solicitări nu produce operații duplicate.** Pentru conflictele concurente asupra aceluiași rating se aplică prioritatea stabilită de specificație: operația directă în TrustNet prevalează asupra celei delegate, iar între operații de aceeași prioritate prevalează ultima procesată.
20. **Revocarea delegării afectează operațiile viitoare.** Ea nu anulează acordurile sau ratingurile deja confirmate.
21. **Dezactivarea unui cont oprește operațiile noi și ascunde reputația actorului**, dar nu șterge automat ratingurile acordate altor actori.

## Justificarea unor decizii

- **Un singur rating curent per evaluator și dimensiune** împiedică multiplicarea influenței unui evaluator prin încheierea mai multor acorduri cu aceeași persoană. Istoricul păstrează versiunile anterioare fără ca acestea să conteze simultan în reputația publică.
- **Imuabilitatea acordului** păstrează legătura dintre acceptul participanților și competențele pentru care pot fi acordate evaluări. O competență nouă necesită un acord nou.
- **Anularea unanimă** protejează participanții: un singur participant nu poate elimina unilateral baza contractuală a drepturilor celorlalți.
- **Mediana și numărul evaluatorilor, fără scor general**, păstrează caracterul multidimensional al reputației și reduc influența valorilor extreme individuale. Mediana nu elimină însă riscul evaluărilor coordonate; alegerea ei rămâne o decizie de validat la nivelul echipei.
- **Separarea celor două intervale de 24 de luni** evită confundarea dreptului de a emite sau modifica un rating cu perioada în care ratingul deja emis contribuie la reputație.


## Referințe

- Specificațiile TrustNet: RF-01–RF-33 și RNF-01–RNF-06.
- Modelul domeniului TrustNet: conceptele și regulile RD-01–RD-22.
- Repository: https://github.com/Olympians-AMSS/TrustNet
- Prezentarea arhitecturii inițiale: https://olympians-amss.github.io/TrustNet/TrustNet.html
- Materialele cursului AMSS: https://traiansf.github.io/class/amss2026/ 
