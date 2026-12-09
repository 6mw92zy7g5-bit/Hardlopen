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

## Cadeaus aanpassen

In \`index.html\` staat de lijst in de JavaScript-array \`gifts\`. Per cadeau kun je de \`id\`, \`category\`, \`title\` en \`description\` aanpassen. Gebruik unieke id's zonder spaties. Voor een nieuw cadeau moet ook een passende illustratie aan het \`icons\`-object worden toegevoegd, of hergebruik een bestaande illustratie.

Let op: de website gebruikt een gedeelde openbare cadeaulijst. Deel de URL/QR-code alleen met jullie genodigden. De Firebase-configuratie in een webpagina is zichtbaar voor bezoekers; de databasebeveiliging wordt daarom afgedwongen door de bovenstaande Firebase Rules.
