# TrustNet — Sinteza dosarului de proiectare

> Acest document este generat automat din fragmentele marcate în fișierele din `dosar/`.
> Pentru detalii, justificări și verificări, accesați contribuțiile complete.

## Cuprins

1. [Specificații TrustNet](dosar/specificatii.md)
2. [Contracte si invarianti](dosar/contracte%20si%20invarianti.md)
3. [Modelarea domeniului — TrustNet](dosar/modelarea_domeniului.md)

## 1. Specificații TrustNet

**Autor:** Condruz Filip - Gabriel  
**Status:** Finalizat  
**Discuție:** [Specificatie — GitHub Discussions #2](https://github.com/Olympians-AMSS/TrustNet/discussions/2)  
**Contribuție completă:** [Deschide documentul](dosar/specificatii.md)

## Specificații — TrustNet

TrustNet este un serviciu independent de reputație multidimensională, reutilizabilă între platforme. Reputația se bazează pe evaluări voluntare între participanții unor acorduri confirmate. Sistemul nu verifică executarea contractelor, nu arbitrează opiniile evaluatorilor și nu păstrează documentele contractuale.

- Acordurile sunt imuabile, semnate de toți participanții și anulabile numai prin unanimitate. Dreptul de evaluare durează 24 de luni de la confirmarea acordului.
- Doar actorii cu identitate verificată extern pot evalua; agenții AI au reputație proprie și pot fi evaluați, dar nu pot evalua.
- Pentru fiecare pereche evaluator–evaluat și caracteristică există o singură notă curentă, între 1 și 10, valabilă 24 de luni de la emitere.
- Reputația publică afișează, pe fiecare caracteristică sau competență, **mediana** și **numărul evaluatorilor**, fără prag minim și fără scor general. Acordurile și evaluările individuale rămân private.
- Sunt prevăzute integrarea cu platforme externe, API public de reputație, istoric privat pentru restaurarea evaluărilor și măsuri împotriva fraudelor.

## 2. Contracte si invarianti

**Autor:** Iorga Iustin Nicolae  
**Status:** In lucru  
**Discuție:** (https://github.com/Olympians-AMSS/TrustNet/discussions/6)  
**Contribuție completă:** [Deschide documentul](dosar/contracte%20si%20invarianti.md)

## Scop și delimitare

Acest capitol definește condițiile pe care operațiile TrustNet trebuie să le respecte și proprietățile care trebuie să rămână adevărate pentru datele sistemului. Contractele descriu precondițiile și postcondițiile operațiilor, iar invarianții exprimă regulile permanente ale domeniului.

Analiza se bazează pe specificațiile funcționale și nefuncționale TrustNet și pe modelul domeniului. Nu descrie arhitectura componentelor, succesiunea interacțiunilor dintre acestea, diagrame de stări sau strategii de testare. Aceste aspecte sunt tratate în capitolele dedicate comportamentului și validării.

## 3. Modelarea domeniului — TrustNet

**Autor:** Petcu Andreea Elena  
**Status:** Finalizat  
**Discuție:** [Modelarea domeniului — GitHub Discussions #5](https://github.com/Olympians-AMSS/TrustNet/discussions/5)  
**Contribuție completă:** [Deschide documentul](dosar/modelarea_domeniului.md)

## Formularea problemei și modelarea domeniului — TrustNet

Problema abordată este lipsa unei reputații reutilizabile între platforme, care să distingă competențele și caracteristicile actorilor și să se bazeze pe colaborări acceptate de participanți. TrustNet permite consultarea reputației fără a certifica executarea contractelor sau adevărul opiniilor exprimate.

- Actorul are identitate stabilă, independentă de numele public, furnizorul de identitate și, pentru agenții AI, operatorul său. Autentificarea este distinctă de verificarea identității.
- Acordul confirmat reunește cel puțin doi participanți distincți și fixează competențele evaluabile. Confirmarea și anularea necesită unanimitate; datele semnate nu se modifică.
- Evaluarea leagă un evaluator, un evaluat, o dimensiune și un acord justificativ. Pentru aceeași combinație evaluator–evaluat–dimensiune există cel mult un rating curent; istoricul nu contribuie direct la reputație.
- Dreptul de evaluare și relevanța ratingului sunt perioade distincte de 24 de luni, calculate de la confirmarea acordului, respectiv emiterea notei.
- Reputația este derivată din ratingurile curente eligibile: mediană și număr de evaluatori distincți pentru fiecare dimensiune, fără scor general. Datele individuale și acordurile sunt private.
- Modelul conceptual precizează identitatea, relațiile, cardinalitățile și regulile domeniului, fără a prescrie clase de implementare, structuri de stocare sau tehnologii. Ambiguitățile privind restaurarea, suspendarea și unificarea competențelor rămân de clarificat.
