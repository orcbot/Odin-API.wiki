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

## Docker Swarm

`@todo`