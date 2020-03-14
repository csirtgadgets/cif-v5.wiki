# Getting Started

By default, the csirtg-fm docker container contains the most [recent build of rules](https://github.com/csirtgadgets/cif-v5/tree/master/rules). To get it to automatically pickup a custom `myrule.yml`, in the same directory you ran `docker-compose up -d`:

```bash
$ mkdir data/rules
$ copy myrule.yml data/rules/
$ docker-compose restart csirtg-fm
```

# Writing Rules

[Help Writing Custom Rules](https://github.com/csirtgadgets/csirtg-fm-v2/wiki)