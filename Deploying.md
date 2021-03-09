## Deploying

Mijn app zal ik gaan hosten op Digitalocean, op digital ocean zal ik in eerste instantie een standaard app builden die mijn main branch op github watched for changes en een rebuild doet bij elke commit.
Later ben ik van plan een eigen droplet in te richten met kubernettes en zal ik proberen een loadbalancer erboven te hangen.

### Redis database

Op Digitalocean heb ik als eerst een redis server aangemaakt die ik nodig heb om mijn session data in te cachen.
De volgende gegeven had ik nodig voordat ik mijn app kon deployen:

- REDIS_USERNAME
- REDIS_PASSWORD
- REDIS_HOST
- REDIS_PORT

Na mijn deployment van mn redis databse heb ik deze gegeven verzameld en ben ik aan de slag gegaan met het deployen van mijn app.

### Redis gotcha's

Een paar dingen die verschrikkelijk mis gingen met de redis implementatie:

Niet weten dat er een verschill is tussen connection string voor lokaal gebruik en gebruik over ssh

```
// Lokaal gebruik
redis://${process.env.REDIS_USER}:${process.env.REDIS_PASS}@${process.env.REDIS_HOST}:${redisPort}

// Gebruik over SSH
rediss://${process.env.REDIS_USER}:${process.env.REDIS_PASS}@${process.env.REDIS_HOST}:${redisPort}
```

Niet weten dat je een empty TLS object moet mee sturen aan de createClient functie van mn npm redis package

```
// Dit werkt
redis.createClient(redisString, {tls: {}})

// Dit werkt niet
redis.createClient(redisString)
```

### Deployen van de app

Voordat ik mijn app kon deployen moest ik een build command schrijven die mijn sass en js compiled:

script:

```
"deploy:assets": "webpack",
```

Digitalocean build command:

```
npm install && npm run deploy:assets
```

Digitalocean run command:

```
node -r esm server.js
```
