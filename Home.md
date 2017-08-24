Welcome to the Odin-API wiki!


## Docker

**Environment: `source/default`**

Build

```shell
docker build -t compiax/odin-api:source-latest .
```

Run database

```shell
docker run \
  -itd \
  --name odin-db-source \
  -p 27017 \
  library/mongo:3.0.14
```

Run API

```shell
docker run \
  -it \
  --rm \
  -e "NODE_ENV=source" \
  -e "DEBUG=odin-api*" \
  --name odin-api-source \
  --link odin-db-source \
  -v /home/node/odin-api/node_modules \
  -v $(pwd):/home/node/odin-api \
  -p 3000:3000 \
  compiax/odin-api:source-latest
```

Run tests

```shell
docker run \
  -it \
  --rm \
  -e "NODE_ENV=source" \
  -e "DEBUG=odin-api*" \
  --name odin-api-source \
  --link odin-db-source \
  -v /home/node/odin-api/node_modules \
  -v $(pwd):/home/node/odin-api \
  -p 3000:3000 \
  compiax/odin-api:source-latest npm test
```

**Environment: `dev`**

Build

```shell
docker build -t compiax/odin-api:dev-latest .
```

Run database

```shell
docker run \
  -itd \
  --name odin-db-dev \
  -p 27017 \
  library/mongo:3.0.14
```

Run API

```shell
docker run \
  -it \
  --rm \
  -e "NODE_ENV=development" \
  -e "DEBUG=odin-api*" \
  --name odin-api-dev \
  --link odin-db-dev \
  -v /home/node/odin-api/node_modules \
  -v $(pwd):/home/node/odin-api \
  -p 3000:3000 \
  compiax/odin-api:dev-latest
```

Run tests

```shell
docker run \
  -it \
  --rm \
  -e "NODE_ENV=development" \
  -e "DEBUG=odin-api*" \
  --name odin-api-dev \
  --link odin-db-dev \
  -v /home/node/odin-api/node_modules \
  -v $(pwd):/home/node/odin-api \
  -p 3000:3000 \
  compiax/odin-api:dev-latest npm test
```

**Environment: `prod`**

Build

```shell
docker build -t compiax/odin-api:latest .
```

Run database

```shell
docker run \
  -itd \
  --name odin-db \
  -p 27017 \
  library/mongo:3.0.14
```

Run API

```shell
docker run \
  -it \
  --rm \
  -e "NODE_ENV=production" \
  -e "DEBUG=odin-api*" \
  --name odin-api \
  --link odin-db \
  -p 3000:3000 \
  compiax/odin-api:latest
```

Run tests

```shell
docker run \
  -it \
  --rm \
  -e "NODE_ENV=prodelopment" \
  -e "DEBUG=odin-api*" \
  --name odin-api \
  --link odin-db \
  -p 3000:3000 \
  compiax/odin-api:latest npm test
```

## Docker Swarm

The following command will be used to deploy the production version of the API
to Docker Swarm:

```shell
docker service create \
  -e "NODE_ENV=production" \
  --name odin-api \
  ---network odin-private
  -p 3000:3000 \
  compiax/odin-api:latest
```
