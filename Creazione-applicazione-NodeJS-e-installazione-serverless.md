Tutorial completo (Manca la parte di serverless): https://nextjs.org/learn/basics/create-nextjs-app/setup

//Questi comandi creano l'applicazione in NextJS, con cd si sposta in quella cartella e la "compila" con run dev che dovrebbe stampare nel CLI un link: localhost:3000 (Se non fate modifiche darà la pagina esempio di nextJS). (Non chiudere il CLI se poi si vuole testare).

npx create-next-app appName
cd appName
npm run dev 

Serverless:
https://github.com/serverless-nextjs/serverless-next.js 

Inserire come variabili d'ambiente "AWS_ACCESS_KEY_ID" e "AWS_SECRET_ACCESS_KEY" (Se volete creare un servizio nuovo bisognerebbe creare da AWS un ruolo nuovo e prendere i valori, altrimenti basta utilizzare quelli di Leonardo)

npm install -g serverless
Creare file "serverless.yml" dentro la cartella del progetto next js con questo contenuto:
"
'#' serverless.yml

myApp:
 component: "@sls-next/serverless-component@1.18.0"
"

Fatto questo è sufficiente usare il comando "serverless" per effettuare il deploy su cloudfront e in automatico crea un bucket.
