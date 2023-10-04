# 1. Login-skærm (login.js):

createLoginFormUI(): Denne funktion opretter HTML-elementer for login-skærmen, herunder et formular med inputfelter til brugernavn og adgangskode samt en login-knap.

handleLogin(): Denne funktion er tilknyttet en eventlistener til login-formularen. Når brugeren klikker på login-knappen, kaldes denne funktion.

displayErrorMessage(message): Denne funktion viser en fejlbesked på skærmen, hvis der opstår valideringsfejl.


*  // Opret et formular-element
*  // Opret inputfelt til brugernavn
*  // Opret inputfelt til adgangskode
*  // Opret en login-knap
*  // Tilføj eventlistener til login-formularen
*  // Hent værdier fra inputfelterne
*  // Kald valideringsfunktionen
*  // Tilføj inputfelter og knap til formen
*  // Tilføj login-formularen til dokumentet (f.eks. til en div med id 'login-container')
*  // Funktion til at vise fejlbeskeder
*  // Opret et fejlmeddelelseselement
*  // Tilføj fejlmeddelelsen til login-skærmen


# 2. Valideringsfunktion (validation.js):

Denne valideringsfunktion tager to argumenter: username (brugernavnet indtastet af brugeren) og password (adgangskoden indtastet af brugeren). Funktionen kontrollerer, om brugernavnet og adgangskoden matcher en bruger i userList-arrayen (hvor brugerdata er gemt). Der fetches fra dette API: https://dummyjson.com/users

*  // der er brug for at: Brugerdata er gemt i en array kaldet 'userList'

*  // Loop gennem brugerlisten for at finde en matchende bruger
*  // Sammenlign indtastet brugernavn med brugernavnet i brugerlisten
*  // Hvis brugernavnet matcher, skal vi kontrollere adgangskoden
*  //hvis Brugernavn og adgangskode er gyldige = adgang til siden
*  // Forkert adgangskode = message til bruger under form: "Forkert adgangskode"
*  // Hvis vi når herhen, blev der ikke fundet nogen matchende bruger. message på siden: "Brugeren blev ikke fundet"


# 3. Hjælpefunktioner (helpers.js):

Dette modul kan indeholde eventuelle hjælpefunktioner, der kræves af de andre moduler, f.eks. funktioner til at formatere data eller håndtere DOM-elementer.

# 4. Hovedapp.js:

* // Hovedapp.js
* // Funktion til at initialisere applikationen
* // Tilføj eventlistener til login-knappen på login-skærmen
* // Hent brugernavn og adgangskode fra inputfelterne
* // Udfør validering af brugernavn og adgangskode (brug en valideringsfunktion)
* // Kald funktionen til håndtering af valideringsresultatet
* // Funktion til at håndtere valideringsresultat
* // Få adgang til fejlbesked-elementet i DOM'en
* // Brugernavn og adgangskode er gyldige
* // Omdiriger brugeren til userlist-siden
* // Brugernavn eller adgangskode er ugyldige
* // Vis fejlbesked og marker de relevante inputfelter
* // Marker brugernavn-inputfeltet som ugyldigt (f.eks. med en rød kant)
* // Marker adgangskode-inputfeltet som ugyldigt (f.eks. med en rød kant)
* // Kald initApp() for at initialisere applikationen

initApp-funktionen er ansvarlig for at initialisere applikationen ved at tilføje en eventlistener til login-knappen. Når brugeren klikker på knappen, henter den brugernavn og adgangskode fra inputfelterne, udfører validering ved hjælp af validateUser-funktionen og kalder derefter handleValidationResult-funktionen for at håndtere valideringsresultatet.

handleValidationResult-funktionen vurderer, om brugernavn og adgangskode er gyldige. Hvis de er gyldige, omdirigeres brugeren til userlist.html-siden ved hjælp af redirectToPage. Hvis de er ugyldige, viser den en fejlbesked og markerer de relevante inputfelter som ugyldige.

Bemærk, at nogle funktioner som validateUser, markFieldAsInvalid, og redirectToPage er antaget at være defineret andre steder i koden eller i separate moduler.








