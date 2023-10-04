# 1. Login-skærm (login.js):

createLoginFormUI(): Denne funktion opretter HTML-elementer for login-skærmen, herunder et formular med inputfelter til brugernavn og adgangskode samt en login-knap.

handleLogin(): Denne funktion er tilknyttet en eventlistener til login-formularen. Når brugeren klikker på login-knappen, kaldes denne funktion.

redirectUserToUserList(): Hvis validering er vellykket, omdirigerer denne funktion brugeren til userlist-siden.

displayErrorMessage(message): Denne funktion viser en fejlbesked på skærmen, hvis der opstår valideringsfejl.

# 2. Valideringsmodulet (validation.js):

validateUser(username, password): Denne funktion bruges til at validere brugernavne og adgangskoder.
# 3. Userlist-siden (userlist.js):

fetchUserData(): Denne funktion bruger Fetch API til at hente brugerdata fra API'en (https://dummyjson.com/users).

displayUserList(userData): Når brugerdata er hentet, viser denne funktion brugerdataene på userlist-siden. Dette kan omfatte oprettelse af en tabel eller liste med brugernavne eller andre oplysninger.

# 4. Hjælpefunktioner (helpers.js):

Dette modul kan indeholde eventuelle hjælpefunktioner, der kræves af de andre moduler, f.eks. funktioner til at formatere data eller håndtere DOM-elementer.
# 5. Hovedapp.js:

initApp(): Denne funktion initialiserer applikationen og håndterer navigationen mellem login-skærmen og userlist-siden.

handleValidationResult(result): Afhængigt af valideringsresultatet, skal denne funktion træffe beslutning om, hvorvidt brugeren skal omdirigeres til userlist-siden eller vises en fejlbesked på login-skærmen.



