#### Gerar arquivos de interfaces para o programa geomodel criar modelos da subsuperfície.

INTERFACEBUILDER é um auxiliar para a criação de arquivos .itf que definem as interfaces e velocidades das camadas dos modelos da subsuperfície gerados pelo programa geomodel.

[Baixe aqui vários exemplos de modelos prontos para testar este programa](https://github.com/Dirack/proSU/wiki/Modelos-de-exemplo) 

#### RESUMO DAS OPÇÕES

[\-h] [\-\-help] [\-v] [\-\-version] [\-m] [\-\-model] [\-i] [\-\-image]

#### DESCRIÇÃO DAS OPÇÕES

**\-h \-\-help**
Exibe essa tela de ajuda e sai

**\-v \-\-version**
Exibe a versão do programa e sai

**-c --create** Criar um novo modelo

**-a --add** Adicionar interface

**-s --see** Ver interfaces geradas

**-r --remove** Remover última interface

#### EXEMPLOS DE USO

* Para gerar um arquivo de interfaces com as dimensões xmin=0 xmax=12 zmin=0 zmax=3.5:

```sh
~$ interfaceBuilder -c arquivo.itf 0 12 0 3.5
```

A primeira interface é a própria superfície de aquisição (zmin constante) gerada no momento da criação do modelo.

* Adicionar uma interface ao modelo com os pontos (0,1), (12,1.5) e slooth 0.6 (vagarosidade ao quadrado):

```sh
~$ interfaceBuilder -a arquivo.itf x=0,12 y=1,1.5 sfill=0.5,0.6
```

* Exibir informações sobre as interfaces e camadas no modelo:

```sh
~$ interfaceBuilder -s arquivo.itf
```

* Para remover a última interface adicionada ao modelo (A primeira interface não pode ser removida):

```sh
~$ interfaceBuilder -r arquivo.itf
```

[Para mais detalhes consulte os manuais de uso dos programas desta biblioteca](https://github.com/Dirack/proSU/blob/master/manuais).