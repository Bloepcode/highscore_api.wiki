API installatie

- Maak een `.env` bestand aan met een poort en een database URL, voorbeeld: 
```
PORT=8000

DATABASE_URL="mysql://di_api:123456789@localhost:3306/di_api?schema=public"
```
- Installeer de dependencies: `npm i`
- Init de database: `npx prisma migrate deploy`
- Start de server: `npm start`