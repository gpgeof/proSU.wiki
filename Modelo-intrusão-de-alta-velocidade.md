> Modelo de uma intrusão de alta velocidade retirado do livro Seismic data processing with SU
> de David Forel e Wayne Pannington.

Baixe este modelo no link a seguir: [forelIntrusaoAltavel.zip](https://github.com/Dirack/proSU/files/4434729/forelIntrusaoAltavel.zip)

* Imagem eps do modelo:

![intrusão](https://user-images.githubusercontent.com/30205197/78509322-9c8a5300-7763-11ea-93b9-b15564a92090.png)

* Arquivo itf para gerar o modelo:

```
# Arquivo de interfaces para o programa geomodel
# As linhas iniciadas com '#' serão ignoradas!
# As linhas marcadas '< >' representam entradas de
# parâmetros dos programas
#
# Este é um modelo do livro Seismic Data Processing With SU de David Forel
# Disponível em: https://github.com/Dirack/proSU/files/4434619/forel2005.zip

# Parâmetros do spsplot para gerar uma imagem eps do modelo
<sp>
gedge=0.5 gtri=2.0 gmin=0.2 gmax=1.0
titlesize=20
labelsize=18 dxnum=1.0 dznum=0.5 wbox=15 hbox=8
title="Modelo intrusão de alta velocidade"
labelz="Profundidade (km)" labelx="Distancia (km)"
</sp>

# Parâmetros do programa trimodel
<tm>
xmin=0 xmax=6 zmin=0 zmax=2 
1 xedge=0,6 
zedge=0,0 
sedge=0,0 
2 xedge=0,2,4,6 
zedge=0.3,0.5,0.2,0.3 
sedge=0,0,0,0 
3 xedge=3,3.5,4,6 
zedge=0.7,0.66,0.66,0.66 
sedge=0,0,0,0 
4 xedge=3,3.5,4,6 
zedge=0.7,0.74,0.74,0.74 
sedge=0,0,0,0 
5 xedge=0,2,4,6 
zedge=1.3,1.3,1.6,1.2 
sedge=0,0,0,0 
6 xedge=0,6 
zedge=2,2 
sedge=0,0 
sfill=1,0.1,0,0,0.44,0,0 
sfill=1,0.7,0,0,0.40,0,0 
sfill=4,0.7,0,0,0.30,0,0 
sfill=1,1.5,0,0,0.20,0,0
kedge=1,2,3,4,5,6 
</tm>
```