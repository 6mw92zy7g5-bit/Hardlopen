# Our Wedding Wishes — installatie

De website staat in de map \`our-wedding-wishes\` van de GitHub Pages-site. De pagina zelf is statisch en gratis. Voor het gezamenlijk afstrepen is een gratis Firebase Realtime Database nodig.

## 1. Maak een gratis Firebase-project

1. Open https://console.firebase.google.com/ en maak een project aan, bijvoorbeeld \`our-wedding-wishes-jm\`.
2. Voeg in Projectinstellingen een web-app toe (het pictogram \`</>\`). De app-naam mag \`Our Wedding Wishes\` zijn.
3. Kopieer de Firebase-configuratie die Firebase toont. Je hebt \`apiKey\`, \`authDomain\`, \`databaseURL\`, \`projectId\` en \`appId\` nodig.

## 2. Schakel anonieme aanmelding in

1. Ga naar Authentication → Sign-in method.
2. Schakel **Anonymous** in en sla op.

Gasten hoeven hierdoor geen account aan te maken of gegevens in te vullen.

## 3. Maak de Realtime Database

1. Ga naar Realtime Database → Create Database.
2. Kies een Europese locatie (bijvoorbeeld Belgium/europe-west1 als die wordt aangeboden).
3. Maak de database aan.
4. Kopieer de exacte Database URL die Firebase toont.

## 4. Stel de databasebeveiliging in

Open Realtime Database → Rules en vervang de regels door:

\`\`\`json
{
  "rules": {
    "wishes": {
      ".read": "auth != null",
      "$gift": {
        ".write": "auth != null && !data.exists() && newData.val() === true",
        ".validate": "newData.isBoolean() && newData.val() === true"
      }
    }
  }
}
\`\`\`

Deze regels laten bezoekers de afstreeplijst lezen en een cadeau één keer op 'gegeven' zetten. Een bestaand vinkje kan via de openbare website niet worden verwijderd of teruggezet. Alleen anonieme Firebase-gebruikers krijgen toegang.

## 5. Koppel Firebase aan de website

Open \`our-wedding-wishes/index.html\` in GitHub en kies Edit. Zoek onderaan naar:

\`\`\`js
const firebaseConfig = {
  apiKey: "VUL_HIER_JE_FIREBASE_API_KEY_IN",
  authDomain: "VUL_HIER_JE_PROJECT.firebaseapp.com",
  databaseURL: "https://VUL_HIER_JE_PROJECT-default-rtdb.europe-west1.firebasedatabase.app",
  projectId: "VUL_HIER_JE_PROJECT",
  appId: "VUL_HIER_JE_APP_ID"
};
\`\`\`

Vervang de voorbeeldwaarden door de waarden uit jouw Firebase-webconfiguratie. Gebruik de databaseURL die Firebase exact toont. Sla de wijziging op met Commit changes.

## 6. Websiteadres

De beoogde GitHub Pages-URL is:

https://6mw92zy7g5-bit.github.io/Hardlopen/our-wedding-wishes/

GitHub Pages is al ingeschakeld voor de repository. Na de commit kan het enkele minuten duren voordat de nieuwe pagina beschikbaar is.


## 7. Stel de e-mailbevestiging in (EmailJS)

De website vraagt nu eerst om een e-mailadres. Het cadeau wordt pas na het bevestigen gereserveerd. Daarna probeert de website een bevestigingsmail te sturen. Hiervoor is een EmailJS-account nodig; zonder deze instellingen wordt een reservering nog niet uitgevoerd.

1. Maak een account aan via https://www.emailjs.com/ en verifieer je eigen account.
2. Voeg bij **Email Services** een e-maildienst toe en koppel het afzenderaccount dat jullie willen gebruiken.
3. Maak bij **Email Templates** een template aan.
4. Stel in de template de ontvanger (**To Email**) in op `{{to_email}}`.
5. Gebruik bijvoorbeeld deze onderwerpregel: `Bevestiging cadeauwens — Jonathan & Marijke`.
6. Zet in de e-mailtekst bijvoorbeeld:

   `Bedankt! Je hebt gekozen voor: {{gift_name}}.`

   `Dit is een bevestiging van je cadeaukeuze voor Jonathan & Marijke.`
7. De website stuurt deze templatevariabelen mee: `to_email`, `gift_name` en `guest_email`.
8. Zoek in EmailJS bij **Account** naar de **Public Key**. Noteer ook de **Service ID** en **Template ID**.
9. Open `our-wedding-wishes/index.html` in GitHub en zoek naar:

   ```js
   const emailConfig={serviceId:"VUL_HIER_SERVICE_ID_IN",templateId:"VUL_HIER_TEMPLATE_ID_IN",publicKey:"VUL_HIER_PUBLIC_KEY_IN"};
   ```

10. Vervang de drie invulvelden door je eigen EmailJS-waarden en commit de wijziging.
11. Het gratis EmailJS-abonnement bevat geen Domain Allowlist. Je hoeft daarom bij **Domains** niets in te vullen; deze allowlist is een betaalde functie. De website schakelt wel extra SDK-bescherming in: headless browsers worden geweigerd en vanuit dezelfde pagina wordt maximaal één e-mailverzoek per 10 seconden toegestaan. Dit zijn aanvullende drempels, geen vervanging voor een server-side domeinallowlist.
12. **Aanbevolen extra bescherming: reCAPTCHA v2.** Maak een reCAPTCHA v2-checkbox aan via https://www.google.com/recaptcha/admin en voeg het domein `6mw92zy7g5-bit.github.io` toe. Open daarna de EmailJS-template, ga naar **Settings**, schakel **Enable reCAPTCHA V2 verification** in en volg de actuele EmailJS-instructies om de site key aan de website en de secret key aan de template te koppelen: https://www.emailjs.com/docs/user-guide/adding-captcha-verification/. Zet de secret key nooit in GitHub of HTML.

**Belangrijk:** gebruik alleen de EmailJS Public Key in de website. Zet nooit een private key, wachtwoord of geheime server-token in de HTML. Test de werking eerst zelf met een eigen e-mailadres.

Als het cadeau succesvol is afgestreept maar EmailJS de e-mail niet kan versturen, blijft het cadeau gereserveerd. Controleer dan de EmailJS-instellingen en neem contact op met de beheerder om de reservering zo nodig handmatig te herstellen via Firebase.

## Cadeaus aanpassen

In \`index.html\` staat de lijst in de JavaScript-array \`gifts\`. Per cadeau kun je de \`id\`, \`category\`, \`title\` en \`description\` aanpassen. Gebruik unieke id's zonder spaties. Voor een nieuw cadeau moet ook een passende illustratie aan het \`icons\`-object worden toegevoegd, of hergebruik een bestaande illustratie.

Let op: de website gebruikt een gedeelde openbare cadeaulijst. Deel de URL/QR-code alleen met jullie genodigden. De Firebase-configuratie in een webpagina is zichtbaar voor bezoekers; de databasebeveiliging wordt daarom afgedwongen door de bovenstaande Firebase Rules.
