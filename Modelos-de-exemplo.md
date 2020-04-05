A seguir alguns exemplos de modelos gerados pelo programa geomodel a partir de arquivos '.itf'.

- [modelo.itf](https://github.com/Dirack/proSU/wiki/modelo.itf)
- [forel5camadas.itf](https://github.com/Dirack/proSU/wiki/Modelo-5-camadas-curvas)
- [forelIntrusaoAltaVel](https://github.com/Dirack/proSU/wiki/Modelo-intrus%C3%A3o-de-alta-velocidade)
- [forelDifrator](https://github.com/Dirack/proSU/wiki/Modelo-ponto-difrator)

Estes podem ser carregados no programa geomodel para gerar o binário lido pelo programa triseis da seguinte maneira:

```sh
~$ ./geomodel -m modelo.bin modelo.itf
```

Para gerar a imagem eps do modelo utilize o seguinte comando:

```sh
~$ ./geomodel -i modelo.bin modelo.itf
```