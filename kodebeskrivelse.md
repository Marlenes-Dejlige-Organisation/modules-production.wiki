# 1. Login-skærm (login.js):

createLoginFormUI(): Denne funktion opretter HTML-elementer for login-skærmen, herunder et formular med inputfelter til brugernavn og adgangskode samt en login-knap.

handleLogin(): Denne funktion er tilknyttet en eventlistener til login-formularen. Når brugeren klikker på login-knappen, kaldes denne funktion.

displayErrorMessage(message): Denne funktion viser en fejlbesked på skærmen, hvis der opstår valideringsfejl.

# 2. Valideringsfunktion (validation.js):

validateUser(username, password): Denne funktion bruges til at validere brugernavne og adgangskoder ved at sfetche fra dette API: https://dummyjson.com/users

## * ##   // der er brug for at: Brugerdata er gemt i en array kaldet 'userList'

## * ##   // Loop gennem brugerlisten for at finde en matchende bruger
## * ##   // Sammenlign indtastet brugernavn med brugernavnet i brugerlisten
## * ##   // Hvis brugernavnet matcher, skal vi kontrollere adgangskoden
## * ##   //hvis Brugernavn og adgangskode er gyldige = adgang til siden
## * ##   // Forkert adgangskode = message til bruger under form: "Forkert adgangskode"
## * ##   // Hvis vi når herhen, blev der ikke fundet nogen matchende bruger. message på siden: "Brugeren blev ikke fundet"


# 3. Hjælpefunktioner (helpers.js):

Dette modul kan indeholde eventuelle hjælpefunktioner, der kræves af de andre moduler, f.eks. funktioner til at formatere data eller håndtere DOM-elementer.
# 4. Hovedapp.js:

initApp(): Denne funktion initialiserer applikationen og håndterer navigationen mellem login-skærmen og userlist-siden.

handleValidationResult(result): Afhængigt af valideringsresultatet, skal denne funktion træffe beslutning om, hvorvidt brugeren skal omdirigeres til userlist-siden eller vises en fejlbesked på login-skærmen.








