# 1. Login-skærm (login.js):

createLoginFormUI(): Denne funktion opretter HTML-elementer for login-skærmen, herunder et formular med inputfelter til brugernavn og adgangskode samt en login-knap.

handleLogin(): Denne funktion er tilknyttet en eventlistener til login-formularen. Når brugeren klikker på login-knappen, kaldes denne funktion.

displayErrorMessage(message): Denne funktion viser en fejlbesked på skærmen, hvis der opstår valideringsfejl.

# 2. Valideringsfunktion (validation.js):

validateUser(username, password): Denne funktion bruges til at validere brugernavne og adgangskoder ved at sfetche fra dette API: https://dummyjson.com/users
// Valideringsfunktion til at kontrollere, om brugernavnet og adgangskoden er gyldige
function validateUser(username, password) {
  // Antagninger: Brugerdata er gemt i en array kaldet 'userList'

  // Loop gennem brugerlisten for at finde en matchende bruger
  for (let i = 0; i < userList.length; i++) {
    const user = userList[i];

    // Sammenlign indtastet brugernavn med brugernavnet i brugerlisten
    if (user.username === username) {
      // Hvis brugernavnet matcher, skal vi kontrollere adgangskoden
      if (user.password === password) {
        // Brugernavn og adgangskode er gyldige
        return { isValid: true, user: user };
      } else {
        // Forkert adgangskode
        return { isValid: false, message: "Forkert adgangskode" };
      }
    }
  }

  // Hvis vi når herhen, blev der ikke fundet nogen matchende bruger
  return { isValid: false, message: "Brugeren blev ikke fundet" };
}


# 3. Hjælpefunktioner (helpers.js):

Dette modul kan indeholde eventuelle hjælpefunktioner, der kræves af de andre moduler, f.eks. funktioner til at formatere data eller håndtere DOM-elementer.
# 4. Hovedapp.js:

initApp(): Denne funktion initialiserer applikationen og håndterer navigationen mellem login-skærmen og userlist-siden.

handleValidationResult(result): Afhængigt af valideringsresultatet, skal denne funktion træffe beslutning om, hvorvidt brugeren skal omdirigeres til userlist-siden eller vises en fejlbesked på login-skærmen.








