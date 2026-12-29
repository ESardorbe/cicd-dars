# CI/CD darsi

Kichik NestJS ilovasi ustida GitHub Actions va Docker mashqi.

- **CI** (`.github/workflows/ci.yml`): har push va PR'da lint, build, testlar (Node 24 va 26), keyin Docker image yig'iladi va konteyner javob berishi tekshiriladi.
- **Docker Hub** (`.github/workflows/docker.yml`): image'ni `esardorbek/ci-cd:latest` ga chiqaradi. Faqat qo'lda ishga tushadi. `DOCKER_USERNAME` (variable) va `DOCKER_PASSWORD` (secret) kerak.

## Ishga tushirish

Node.js 24 yoki undan yangi versiya kerak.

```bash
npm install
npm run start:dev      # http://localhost:3000
```

Docker bilan:

```bash
docker build -t lesson8 .
docker run --rm -p 3000:3000 lesson8
```

Port `.env` dagi `PORT` bilan o'zgaradi (namuna: `.env.example`).

## Test

```bash
npm test
npm run test:e2e
```
