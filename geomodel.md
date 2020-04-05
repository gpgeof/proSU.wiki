#### Gerar modelo da subsuperfície para o programa triseis do SU.

GEOMODEL é uma interface para gerar modelos da subsuperfície com o programa trimodel e spsplot do pacote de
processamento sísmico SU. Este programa gera o modelo a partir das interfaces descritas em arquivo '.itf' gerado pelo programa interfaceBuilder.

[Baixe aqui vários exemplos de modelos prontos para testar este programa](https://github.com/Dirack/proSU/wiki/Modelos-de-exemplo) 

#### RESUMO DAS OPÇÕES

[\-h] [\-\-help] [\-v] [\-\-version] [\-m] [\-\-model] [\-i] [\-\-image]

#### DESCRIÇÃO DAS OPÇÕES

\-h \-\-help

Exibe essa tela de ajuda e sai

\-v \-\-version

Exibe a versão do programa e sai

\-m \-\-model

Gerar o modelo de interfaces no fomato binário lido pelo programa triseis

\-i \-\-image

Gerar imagem eps de modelo gerado com a opção -m

#### EXEMPLOS DE USO

* Para gerar um modelo em formato binário a partir de um arquivo de interfaces:

```sh
~$ geomodel -m <modelo.bin> <interfaces.itf>
```

* Para gerar uma imagem eps a partir do arquivo binário gerado anteriormente e do arquivo de interfaces:

```sh
~$ geomodel -i <modelo.bin> <interfaces.itf>
```

[Para mais detalhes consulte os manuais de uso dos programas desta biblioteca](https://github.com/Dirack/Shellinclude/blob/master/manuais) (Manual ainda não disponível).