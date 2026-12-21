# Toetsplanner online zetten

Na deze stappen staat de toetsplanner op een eigen webadres. Jij, je vrouw en je dochter loggen in met een Google-account en werken in dezelfde planning, op de computer en op de telefoon. Wat de één invult of afvinkt, ziet de ander meteen.

Je hebt nodig: een Google-account (voor Firebase) en ongeveer 15 minuten. Alles is gratis.

In deze repository staan:
- `index.html`: de app
- `firestore.rules`: de toegangsregels (wie mag erin)
- `INSTALLATIE.md`: deze uitleg

---

## Stap 1: Firebase-project maken (de online opslag)

1. Ga naar https://console.firebase.google.com en log in met je Google-account.
2. Klik op **Project maken** (of *Create a project*). Noem het bijvoorbeeld `toetsplanner`.
3. Google Analytics heb je niet nodig: zet het uit. Klik op **Project maken**.

Firebase is gratis (het "Spark"-abonnement). Je hoeft geen betaalgegevens in te vullen.

## Stap 2: Inloggen met Google aanzetten

1. Kies links in het menu **Build → Authentication** en klik op **Aan de slag** (*Get started*).
2. Kies bij **Sign-in method** de optie **Google**, zet de schakelaar aan, kies je e-mailadres als support-adres en klik op **Opslaan**.

## Stap 3: Database aanmaken

1. Kies links **Build → Firestore Database** en klik op **Database maken**.
2. Locatie: kies een locatie in Europa, bijvoorbeeld `eur3 (europe-west)`.
3. Kies **Starten in productiemodus**. Klik op **Maken**.

## Stap 4: Bepalen wie erin mag

1. Ga in Firestore naar het tabblad **Regels** (*Rules*).
2. Kopieer de tekst uit `firestore.rules` naar een teksteditor en vervang de drie voorbeeldadressen door de Google-adressen van jou, je vrouw en je dochter. Schrijf ze in kleine letters, met aanhalingstekens en komma's zoals in het voorbeeld. Meer of minder adressen mag ook.
3. Kopieer de hele tekst, vervang daarmee alles in het regelvak en klik op **Publiceren**.

> Zet de echte e-mailadressen **niet** in `firestore.rules` in deze repository: die is openbaar. Ze horen alleen in de Firebase-console.

Wil je later iemand toevoegen of weghalen? Pas dan alleen deze lijst aan en klik opnieuw op Publiceren.

> **Let op bij schoolaccounts:** veel scholen staan niet toe dat je met het schoolaccount inlogt bij andere sites. Lukt het inloggen niet, gebruik dan een gewoon Gmail-adres voor je dochter.

## Stap 5: De app koppelen aan het project

1. Klik linksboven op het tandwiel naast **Projectoverzicht → Projectinstellingen**.
2. Klik onder **Je apps** op het web-icoon **`</>`**. Geef de app een naam (bijvoorbeeld `toetsplanner`). Firebase Hosting hoef je **niet** aan te vinken. Klik op **App registreren**.
3. Je ziet nu een stukje code met `const firebaseConfig = { apiKey: "...", authDomain: "...", ... }`.
   **Kopieer alleen het deel tussen de accolades, inclusief de accolades.**

Nu zijn er twee mogelijkheden:
- **Makkelijkst:** stuur dit stukje naar Claude. Claude zet het dan in `index.html` in deze repository.
- **Zelf doen:** open `index.html` op GitHub en klik op het potloodje (*Edit this file*). Zoek bovenaan de regel
  `window.FIREBASE_CONFIG = null;`
  en vervang `null` door het gekopieerde stuk, zodat er bijvoorbeeld staat:
  `window.FIREBASE_CONFIG = { apiKey: "AIza...", authDomain: "toetsplanner-xxxx.firebaseapp.com", projectId: "toetsplanner-xxxx", ... };`
  Klik op **Commit changes**.

Het is geen probleem dat deze gegevens in de website staan: ze zijn bedoeld om openbaar te zijn. De beveiliging zit in de regels van stap 4.

## Stap 6: De website online zetten (GitHub Pages, gratis)

1. Ga op GitHub naar deze repository, open **Settings** en kies links **Pages**.
2. Kies bij **Source** de optie **Deploy from a branch**. Kies bij **Branch** `main` en de map `/ (root)`, en klik op **Save**.
3. Na een minuut of twee staat de website op:
   `https://simonanink.github.io/toetsplanner-stella/`

## Stap 7: Het webadres toestaan in Firebase

1. Ga in Firebase naar **Authentication → Settings → Authorized domains** (*Geautoriseerde domeinen*).
2. Klik op **Domein toevoegen** en vul in: `simonanink.github.io`

Sla je deze stap over, dan krijg je bij het inloggen een foutmelding.

## Stap 8: Eerste keer gebruiken

1. Open het webadres en klik op **Inloggen met Google**.
2. **Bestaande planning overzetten:** open de oude versie (`toetsplanner.html` op de Mac van je dochter) en klik bij **Instellingen** op **Back-up downloaden**. Klik daarna op de website bij **Instellingen** op **Back-up terugzetten** en kies dat bestand. Alles staat dan online.
3. Stuur het webadres naar je vrouw en je dochter. Zij loggen in met het Google-adres dat je in stap 4 hebt toegevoegd.

## Op de telefoon (iPhone)

Open het webadres in Safari, tik op het deel-icoon en kies **Zet op beginscherm**. De toetsplanner staat dan als app-icoon op het beginscherm.

## Later een nieuwe versie van de app plaatsen

Zet de nieuwe `index.html` in de `main`-branch van deze repository. GitHub Pages zet hem binnen een paar minuten online. De gegevens blijven gewoon bewaard, want die staan in Firebase en niet in het bestand. Zorg wel dat de `FIREBASE_CONFIG` in de nieuwe versie is ingevuld.

## Goed om te weten

- **Tegelijk werken:** wat de één verandert, verschijnt binnen een seconde bij de ander. Typt iemand net in een veld, dan wordt het scherm pas bijgewerkt als hij of zij klaar is, zodat er niets verloren gaat.
- **Zonder internet:** wat al geladen was blijft zichtbaar en aanpassingen worden verstuurd zodra er weer verbinding is.
- **Back-up:** download af en toe via **Instellingen → Back-up downloaden** een back-up voor de zekerheid.
- **Geen toegang?** Dan staat het e-mailadres niet (goed gespeld) in de regels van stap 4.
