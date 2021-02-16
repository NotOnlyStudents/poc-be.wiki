# AWS Cognito
Congito è l'identity manager fornito da AWS che utilizza OAuth.

## Pools
I pools sono dei contentitori e si dividono in due:

### User Pools
Uno User Pool è una cartella di Cognito che contiene utenti.
Uno userpool offre:
- il servizio di e sign-in e sing-up anche attraverso account social
- UI corrispettiva per sign-in e sign-out
- multi-factor authentication 
- Gestire il flusso di autenticazione con dei trigger per AWS Lambda
- Specificare informazioni da associare a un certo utente

Noi utilizziamo un pool con queste caratterisitiche:

- L'utente viene identificato nel pool da quello che si chiama username che nel nostro corrisponde all'email
- L'email è autoverificata da cognito con un codice in fase di registrazione
- L'utente ha associato attraveso lo schema fornito il suo nome e l'indirizzo


