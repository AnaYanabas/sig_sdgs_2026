# Calor e vulnerabilidade em Curitiba: por onde começar a adaptação ao calor urbano

**Equipe:** Larissa Ragusa Bomfim (PPGCIS/PUCPR, aluna da disciplina de SIG / Análises Espaciais da UFPR)  
**ODS 13:** Ação contra a mudança global do clima · **Meta 13.1:** reforçar a resiliência e a capacidade de adaptação a riscos relacionados ao clima  
**Área de estudo e período:** Curitiba (PR), 3.190 setores censitários do Censo 2022; temperatura de superfície das temporadas quentes de 2014/15 a 2024/25  
**Mapa interativo:** [Abrir mapa no GitHub Pages](https://labgeolivreufpr.github.io/sig_sdgs_2026/ods13_calor-curitiba/) · [Arquivo de entrada da exportação](index.html)

## Pergunta e ligação com o ODS

Onde o calor de superfície que se repete verão após verão encontra mais pessoas vulneráveis, e qual Regional de Curitiba deveria ser estudada primeiro para orientar a adaptação ao calor?

A meta 13.1 pede resiliência e capacidade de adaptação a riscos climáticos. O calor extremo é um desses riscos, e o risco nasce do encontro entre perigo, exposição e vulnerabilidade (IPCC). O trabalho usa três análises espaciais para mostrar onde esses três componentes coincidem e para escolher, com uma regra declarada antes do cálculo e sem pesos atribuídos por especialistas, a Regional de aprofundamento. Ele é a Etapa 2 de uma pesquisa de mestrado sobre a persistência da temperatura de superfície em Curitiba.

## Dados

| Camada ou tabela | Fonte ou link | Ano ou data de extração | Uso na análise |
| --- | --- | --- | --- |
| Persistência dos hotspots relativos de temperatura de superfície, células de 100 m | Landsat 8 e 9, Coleção 2 ([USGS](https://www.usgs.gov/landsat-missions/landsat-collection-2)), processados no [Google Earth Engine](https://earthengine.google.com) (Etapa 1 da pesquisa) | Temporadas de outubro a março, 2014/15 a 2024/25; processamento em 2026 | C1, perigo: fração das temporadas em que a célula ficou entre os 10% mais quentes da cidade |
| Trajetórias térmicas | Etapa 1 da pesquisa, a partir da mesma série | 2026 | C4, aquecimento: fração do setor em trajetória crônico-intensificando ou emergente |
| Malha de setores censitários | IBGE, Censo Demográfico 2022 ([censo2022.ibge.gov.br](https://censo2022.ibge.gov.br)) | Publicação de 2024 | Unidade de análise |
| Moradores, idade e renda do responsável por setor | IBGE, Censo Demográfico 2022, resultados do universo | Publicações de 2024 e 2025 | C2, exposição; C3, vulnerabilidade |
| Endereços com coordenadas e espécie | IBGE, Cadastro Nacional de Endereços para Fins Estatísticos (CNEFE 2022) | Extraído em 12/11/2026 | Distribuição dos moradores dentro do setor (dasimetria) e tipologia funcional |
| Fração urbanizada da célula | [MapBiomas](https://brasil.mapbiomas.org), Coleção 11, classe 24 | Mediana de 2014 a 2025 | C2, densidade de moradores na área urbanizada |
| Zonas climáticas locais (LCZ) | Demuzere et al. (2022), [doi:10.5194/essd-14-3835-2022](https://doi.org/10.5194/essd-14-3835-2022) | Mapa de 2018 | Tipologia funcional (residencial, produtiva, mista) |
| Regionais administrativas | [IPPUC](https://ippuc.org.br) | 2025 | Leitura dos resultados e seleção da Regional |

Todos os dados em grade foram levados à mesma grade de 100 m, em SIRGAS 2000 / UTM 22S (EPSG:31982), e só então transferidos aos setores.

## Métodos e resultados

Cada setor recebeu quatro atributos: **C1 perigo** (persistência média ponderada pelos moradores, com os moradores distribuídos pelos endereços de domicílios do CNEFE), **C2 exposição** (densidade de moradores na área urbanizada), **C3 vulnerabilidade** (média dos escores robustos de % de 60 anos ou mais, % de 0 a 4 anos e renda do responsável com sinal invertido) e **C4 aquecimento**. Entraram nas análises 3.093 setores e 1.750.047 moradores (98,7% da população); os demais aparecem em cinza ou branco como "Fora do agrupamento".

### Análise 1 · Tipos socioterritoriais e escolha da Regional

- **Método e parâmetros:** agrupamento por k-médias (k-means++, 50 partidas) dos quatro atributos, com C2 em log(1 + x) e padronização pela mediana e pela amplitude interquartil; número de tipos entre 2 e 8 pela maior silhueta média (k = 5; silhueta 0,30). A estabilidade de cada tipo foi medida em 200 reamostragens bootstrap pelo índice de Jaccard (estável se ≥ 0,75). O tipo prioritário é o tipo estável de maior escore, sendo o escore o menor valor entre perigo e vulnerabilidade (regra não compensatória). Em cada reamostragem, contaram-se os moradores do tipo prioritário em setores residenciais e mistos de cada Regional; a regra, fixada antes do cálculo, escolhe a Regional que fica em 1º lugar em pelo menos metade das reamostragens, no espírito dos índices de aceitabilidade do SMAA-2. Python (scikit-learn, GeoPandas).
- **Resultado e leitura do mapa:** abra a camada **Mapa 1 · Tipos socioterritoriais**. O tipo A, em vermelho-escuro, junta calor persistente (persistência mediana 0,49) e renda baixa (renda mediana do responsável R$ 2.835): são 586 setores e 344.848 moradores, e o tipo é estável (Jaccard 0,90). Ele se concentra no leste e no sul. A Regional **Cajuru**, com contorno preto grosso, tem 81.662 moradores no tipo A e ficou em 1º lugar em **200 das 200 reamostragens**; o Bairro Novo ficou em 2º. O tipo B não é interpretado, por ser instável (Jaccard 0,71). Clique em um setor para ver os seus atributos.

### Análise 2 · Agrupamentos locais do perigo (LISA)

- **Método e parâmetros:** I de Moran global e local (LISA; Anselin, 1995) de C1 nos 3.093 setores, vizinhança do tipo rainha (em média 6,1 vizinhos, sem setores isolados), pesos padronizados por linha, 999 permutações condicionais, semente fixa, p < 0,05; também se informa a correção pela taxa de falsas descobertas. Python (libpysal 4.15, esda 2.10).
- **Resultado e leitura do mapa:** abra a camada **Mapa 2 · Agrupamentos locais do perigo (LISA)**. O perigo tem forte autocorrelação espacial (I de Moran global 0,715; pseudo-p 0,001). Há 555 setores alto-alto (vermelho), 955 baixo-baixo (azul), 9 alto-baixo, 23 baixo-alto e 1.551 não significativos; com a correção pela taxa de falsas descobertas, 404 setores continuam alto-alto. O Cajuru tem o maior número de setores alto-alto (148, com 98.498 moradores), seguido do Bairro Novo (124), do Boqueirão (120) e da CIC (67). A LISA não usa a vulnerabilidade, e mesmo assim 72% dos setores alto-alto são do tipo A.

### Análise 3 · Perigo × vulnerabilidade (classificação bivariada)

- **Método e parâmetros:** sobreposição de C1 e C3, cada um dividido em tercis dos setores (cortes de C1: 0,01 e 0,19; de C3: −0,12 e 0,13), em nove classes; legenda em matriz 3 × 3, com rampa vermelha para o perigo e azul para a vulnerabilidade. Sem pesos e sem agrupamento.
- **Resultado e leitura do mapa:** abra a camada **Mapa 3 · Perigo × vulnerabilidade**. Os tons mais escuros (marrom) mostram os setores com os dois critérios altos: 535 setores e 299.447 moradores, 78.965 deles no Cajuru, a Regional com mais moradores nessa classe. As três análises, feitas por caminhos diferentes, apontam os mesmos núcleos no leste e no sul da cidade.

## Limitações

- A temperatura de superfície é medida de dia, por volta das 10 h. Não é a temperatura do ar nem o calor da noite, e a persistência é relativa: mostra onde o calor se repete, e não o aquecimento da cidade inteira.
- O Censo 2022 é um retrato único sobre uma série de 11 anos, e o mapa LCZ é de 2018. Cerca de 6,7% do município não tinha temperatura no produto oficial; a lacuna foi reconstruída na Etapa 1 (89,2% recuperados) e testada em três cenários de incerteza.
- Relações entre setores não valem para indivíduos, e os resultados dependem da escala dos setores e das Regionais (problema da unidade de área modificável).
- A silhueta de 0,30 indica estrutura fraca: os tipos são recortes de um contínuo, e por isso a estabilidade foi testada. A LISA depende da vizinhança escolhida e faz milhares de testes simultâneos.
- A regra conta o número de moradores. Pela proporção da população no tipo A, o Bairro Novo ficaria à frente; essa leitura entra como sensibilidade na dissertação.
- Houve um desvio, registrado depois de ver o resultado: a correção de um erro no cálculo da posição percentil, que antes levava ao Tatuquara. Com a correção, a Regional passou a ser o Cajuru, que também fica em 1º com um índice com pesos calculado antes e com qualquer número fixo de tipos entre 3 e 8.

## Produtos e créditos

- Mapa interativo: [index.html](index.html), exportado do QGIS com o qgis2web (Leaflet).
- Mapas em A4 (PDF): [Mapa 1 · Tipos socioterritoriais](Mapa1_tipologia_socioterritorial_A4.pdf) · [Mapa 2 · LISA do perigo térmico](Mapa2_LISA_perigo_termico_A4.pdf) · [Mapa 3 · Perigo × vulnerabilidade](Mapa3_bivariado_perigo_vulnerabilidade_A4.pdf)
- Versão anterior do mapa web, no uMap: [Calor e vulnerabilidade em Curitiba · ODS 13](https://umap.openstreetmap.fr/pt-br/map/calor-e-vulnerabilidade-em-curitiba-ods-13_1489316)
- O relatório, em formato de artigo, é entregue à professora da disciplina separadamente.
- Software: Google Earth Engine, Python (GeoPandas, scikit-learn, libpysal, esda, spopt, matplotlib), QGIS e qgis2web.
- Dados: Landsat (USGS/NASA), IBGE (Censo 2022 e CNEFE), MapBiomas, Demuzere et al. (2022) e IPPUC. Mapa base: © colaboradores do OpenStreetMap. As camadas publicadas trazem apenas dados agregados por setor censitário, de bases públicas.
