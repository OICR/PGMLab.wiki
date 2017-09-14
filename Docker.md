##Install

https://docs.docker.com/engine/getstarted/step_one/

##Create container

```bash
docker build -t pgmlab - < Dockerfile
```

##Run commands in container

```bash
docker run -it pgmlab /bin/bash
```

Then follow instructions from [Tutorial](https://github.com/OICR/PGMLab/wiki/Tutorial-Command-Line-Interface)

## getting built docker image

```bash
docker pull oicr/pgmlab
```