#### Gerar modelo da subsuperfície para o programa triseis do SU.

[Baixe aqui vários exemplos de modelos prontos para testar este programa](https://github.com/Dirack/proSU/wiki/Modelos-de-exemplo) 

GEOMODEL é uma interface para gerar modelos da subsuperfície com o programa trimodel e spsplot do pacote de
processamento sísmico SU. Este programa gera o modelo a partir das interfaces descritas em arquivo '.itf' gerado pelo programa interfaceBuilder

RESUMO DAS OPÇÕES

[ -h | -v | -m | -i ]

DESCRIÇÃO DAS OPÇÕES

	-h --help Exibe essa tela de ajuda e sai
	-v --version Exibe a versão do programa e sai
	-m --model Gerar o modelo de interfaces no fomato do trimodel
	-i --image Gerar imagem eps de modelo gerado com -m

EXEMPLO DE USO
	~$ geomodel -m <modelo.bin> <interfaces.itf>
	~$ geomodel -i <modelo.bin> <interfaces.itf>

[Para mais detalhes consulte os manuais de uso dos programas desta biblioteca](https://github.com/Dirack/Shellinclude/blob/master/manuais) (Manual ainda não disponível).