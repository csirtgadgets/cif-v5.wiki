# Getting Started

By default, the csirtg-fm docker container contains the most [recent build of rules](https://github.com/csirtgadgets/cif-v5/tree/master/rules). To get it to automatically pickup a custom `myrule.yml`, in the same directory you ran `docker-compose up -d`:

```bash
$ mkdir data/rules
$ copy myrule.yml data/rules/
$ docker-compose restart csirtg-fm
```

Your docker-compose.yml file should already have the following volume mapping, if it doesn't add it:

```yaml

csirtg-fm:
    depends_on:
      - cif-router
    image: csirtgadgets/csirtg-fm:latest
    container_name: csirtg-fm
    volumes:
      - ./data/fm:/var/lib/fm
      - ./data/cif:/var/lib/cif
      - ./data/rules:/local_rules  # copy your to data/rules, they'll be picked up automatically
```

Your `csirtg-fm` docker container will automatically pick up the rules mapped to `/local_rules` in its local filesystem mapping.

# Writing Rules

[Help Writing Custom Rules](https://github.com/csirtgadgets/csirtg-fm-v2/wiki)