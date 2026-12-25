# Local run

Run Kisan Haat on your machine. This needs access to the private source repository. [Back to the README](../README.md)

```bash
cd server && cp .env.example .env
docker compose up -d db
npm install && npm run migrate && npm run seed && npm run dev

cd ../web && npx --yes serve -l 4173
cd ../admin && npm install && npm run dev
cd ../mobile && npm install && npm run web
```

The API listens on `0.0.0.0:4310`. Production deployment: [DEPLOY.md](../DEPLOY.md).
