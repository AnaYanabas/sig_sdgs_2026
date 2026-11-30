# [ODS 11 | Análises Espaciais de Paisagem e Acessibilidade das Unidades de Conservação na Ilha de Florianópolis]

**Autora:** [Carolina Freitas Scherer]  
**ODS:** [11 - Cidades e Comunidades Sustentáveis] · **Meta relacionada:** [11.4 e 11.7]  
**Área de estudo e período:** [Unidades de Conservação na Ilha de Florianópolis - SC, dados até 2026]  
**Mapa interativo:** [Abrir mapa no GitHub Pages](https://labgeolivreufpr.github.io/sig_sdgs_2026/ods-11_atratividade-ucs/)

## Pergunta e ligação com o ODS

[A principal pergunta que este trabalho busca responder é: 

*Quais as unidades de conservação da Ilha de Florianópolis que apresentam maior atratividade para a realização de atividades de visitação, educação ambiental e pesquisa científica?*

 Para responder essa questão, propõe-se a realização de três análises espaciais, com os seguintes objetivos:

1. Identificar as unidades de conservação na Ilha de Florianópolis com maior diversidade potencial de paisagens, a partir dos componentes da hidrologia, geomorfologia, vegetação e áreas úmidas;
2. Identificar as unidades de conservação na Ilha de Florianópolis com maior acessibilidade visual, considerando áreas próximas à trilhas como acessíveis visualmente; e
3. Identificar as unidades de conservação na Ilha de Florianópolis com maior acessibilidade física, considerando o tempo estimado de visitação, através das trilhas existentes e do ganho acumulado de elevação, utilizando a Regra de Naismith.

Entende-se que os objetivos desta pesquisa contribuem para a promoção de cidades e comunidades sustentáveis (ODS 11), em especial para as duas metas:

11.4 Fortalecer esforços para proteger e salvaguardar o patrimônio cultural e natural do mundo - uma vez que os resultados indicam UCs propícias para a realização de atividades de visitação, educação ambiental e pesquisa científica, contribuindo para a valorização do patrimônio natural e para o aumento do conhecimento científico sobre as unidades de conservação; e
11.7 Até 2030, proporcionar o acesso universal a espaços públicos seguros, inclusivos, acessíveis e verdes, particularmente para as mulheres e crianças, pessoas idosas e pessoas com deficiência - em especial com a análise de acessibilidade física, a presente pesquisa indica UCs prioritárias para melhoria de infraestrutura, visando a otimização do acesso para visitação às áreas verdes protegidas e a indicação de áreas mais acessíveis para grupos prioritários.]

## Dados

| Camada ou tabela | Fonte ou link | Ano ou data de extração | Uso na análise |
| --- | --- | --- | --- |
| [alt_cn] | [Prefeitura de Florianópolis] | [2020] | [Permitiu o cálculo de ganho de altitude acumulado nas trilhas das UCs, dado determinante para o Índice de Acessibilidade Física proposto.] | [banhados] | [Prefeitura de Florianópolis] | [2023] | [Integrou a análise das paisagens potenciais das UCs, configurando uma categoria de paisagem e o grupo "Áreas Úmidas".] | [costoes] | [Prefeitura de Florianópolis] | [2023] | [Integrou a análise das paisagens potenciais das UCs, configurando uma categoria de paisagem e integrando o grupo "Geomorfologia".] | [dunas] | [Prefeitura de Florianópolis] | [2023] | [Integrou a análise das paisagens potenciais das UCs, configurando uma categoria de paisagem e integrando o grupo "Geomorfologia".] | [gvw_cursos_dagua_linear] | [Prefeitura de Florianópolis] | [2023] | [Integrou a análise das paisagens potenciais das UCs, na categoria de paisagem "Cursos dagua" e integrando o grupo "Hidrologia".] | [gvw_cursos_dagua_poligono] | [Prefeitura de Florianópolis] | [2023] | [Integrou a análise das paisagens potenciais das UCs, na categoria de paisagem "Cursos dagua" e integrando o grupo "Hidrologia".] | [gvw_massas_aguas] | [Prefeitura de Florianópolis] | [2023] | [Integrou a análise das paisagens potenciais das UCs, configurando uma categoria de paisagem e integrando o grupo "Hidrologia".] | [gvw_unidades_conservacao] | [Prefeitura de Florianópolis] | [conforme legislação] | [É a unidade territorial de estudo para todas as análises executadas.] | [lagoas] | [Prefeitura de Florianópolis] | [2023] | [Integrou a análise das paisagens potenciais das UCs, configurando uma categoria de paisagem e integrando o grupo "Hidrologia".] | [praias] | [Prefeitura de Florianópolis] | [2016] | [Integrou a análise das paisagens potenciais das UCs, configurando uma categoria de paisagem e integrando o grupo "Geomorfologia".] | [promontorios_e_tombolos] | [Prefeitura de Florianópolis] | [2023] | [Integrou a análise das paisagens potenciais das UCs, configurando uma categoria de paisagem e integrando o grupo "Geomorfologia".] | [restingas_em_formacao] | [Prefeitura de Florianópolis] | [2016] | [Integrou a análise das paisagens potenciais das UCs, configurando uma categoria de paisagem e integrando o grupo "Vegetação".] | [vegetacao] | [Prefeitura de Florianópolis] | [2016] | [Integrou a análise das paisagens potenciais das UCs, configurando diversas categorias de paisagem e integrando o grupo "Vegetação".] | [Trilhas_Caminhos_FLN_PMs] | [Prefeitura de Florianópolis] | [acesso em 2026] | [Possibilitou as análises de acessibilidade visual e física das UCs.] | [ilha de santa catarina] | [Colaboradores OpenStreetMap] | [2026] | [É o recorte territorial das análises executadas.] | [ESRI Satellite] | [ESRI World Imagery] | [variável] | [Utilizado como plano de fundo para os produtos das análises espaciais.] |
## Métodos e resultados

### Análise 1 · [Análise da diversidade potencial de paisagens no interior das unidades de conservação da Ilha de Florianópolis, a partir dos componentes da hidrologia, geomorfologia, vegetação e áreas úmidas]

- **Método e parâmetros** — [As análises espaciais foram realizadas no software QGIS, utilizando o sistema de referência espacial SIRGAS 2000 / UTM Zona 22 Sul (EPSG:31982), de forma a garantir a compatibilidade métrica entre as camadas vetoriais utilizadas. A unidade de análise adotada foram as Unidades de Conservação terrestres localizadas na Ilha de Florianópolis, no município de Florianópolis - SC.

Inicialmente, as camadas vetoriais de multipolígonos "banhados", "cursos d'água - polígono", "lagoas", "massas d'água", "vegetação", "restingas em formação", "promontórios e tômbolos", "praias", "costões" e "dunas", e a camada vetorial de string de linha "cursos d'água - linear" foram recortadas utilizando como máscara o limite territorial da Ilha de Florianópolis, por meio da ferramenta Recortar. 

Em seguida, de forma a eliminar possível duplicidade de valores, foi utilizada a ferramenta Diferença entre as camadas "restinga em formação" e "vegetação", preservando apenas as áreas exclusivas da primeira camada. Da mesma forma, foi utilizada a ferramenta Diferença Múltipla na camada "massas d'água" utilizando como camadas de sobreposição as lagoas, os cursos d'água poligonais e os banhados. Esse procedimento permitiu manter apenas as feições não representadas pelas demais camadas temáticas.

Após a eliminação das sobreposições, foram criados os atributos "categoria" e "grupo" para cada camada. O atributo "categoria" corresponde ao tipo específico de paisagem representado pela feição, enquanto o atributo "grupo" corresponde à sua classificação em uma das seguintes macroclasses: Vegetação, Hidrologia, Geomorfologia ou Áreas Úmidas. 

As camadas resultantes foram integradas por meio da ferramenta Mesclar Camadas Vetoriais, originando a camada "paisagens potenciais". Paralelamente, a camada de unidades de conservação foi filtrada para manter apenas as feições classificadas como terrestres, gerando a camada "UCs terrestres", utilizada como base para todas as análises subsequentes. 

Foi realizada, então, a operação Intersecção entre essa nova camada e a camada "paisagens potenciais", resultando em uma camada das contendo as informações de categoria e grupo das paisagens para cada unidade de conservação. 

Para chegar à quantificação da diversidade paisagística, foram realizadas duas operações independentes de Estatística por Categoria: uma para o atributo "categorias" e outra para o atributo "grupos". Em ambos os casos, as unidades de conservação constituíram a variável de agrupamento e foi adotada a estatística unique, correspondente à quantidade de valores distintos observados, originando os atributos "riqueza_cat" para categorias ou "riqueza_grp" para grupos. Para permitir a comparação entre métricas com diferentes amplitudes, os resultados foram normalizados em escala de 0 a 1. 

A riqueza de categorias foi normalizada pela expressão: RC = riqueza_cat / 16, em que 16 corresponde ao número total de categorias identificadas na base de dados. 

A riqueza de grupos foi normalizada pela expressão: RG = riqueza_grp / 4, em que 4 corresponde ao número total de grupos considerados na análise.

Para unir esses dados à camada das unidades de conservação, foi realizada uma União de Atributos pelo Valor de Campo, a partir do atributo contendo o nome das unidades de conservação. Com as UCs com as informações estatísticas, o passo final foi a criação do Índice de Diversidade Paisagística Potencial (IDPP), através da soma dos campos "RC" e "RG". Para fins de representação cartográfica, os valores do IDPP foram classificados pelo método dos quartis, agrupados em três classes.  

- **Resultado e leitura do mapa** — [Para visualizar o resultado dessa etapa, ative o grupo de camadas IDPP, que contém a camada Categorias e Grupos de Paisagem, que representa as categorias de paisagem utilizadas para a análise, e a camada UCs Índice de Diversidade Paisagística Potencial, com o resultado numérico e a categorização da análise realizada. Essa análise indica a localização das UCs com mais diversidade de unidades fitofisionômicas, de corpos d'água e de formações geológicas, como costões e promontórios. Observa-se que as UCs com interface costeira prevalecem na análise, assim como as unidades de maior área. Esses dados podem contribuir para a formulação e execução de políticas públicas, especialmente aquelas relacionadas à atividades de educação ambiental e de monitoramento - no que tange à priorização de áreas, visto que indica potencial riqueza de ecossistemas e paisagens das unidades de conservação.

### Análise 2 · [Análise da acessibilidade visual no interior das unidades de conservação da Ilha de Florianópolis, considerando áreas próximas à trilhas como acessíveis visualmente.]

- **Método e parâmetros** — [As análises espaciais foram realizadas no software QGIS, utilizando o sistema de referência espacial SIRGAS 2000 / UTM Zona 22 Sul (EPSG:31982), de forma a garantir a compatibilidade métrica entre as camadas vetoriais utilizadas. A unidade de análise adotada foram as Unidades de Conservação terrestres localizadas na Ilha de Florianópolis, no município de Florianópolis - SC.

Inicialmente, a camadas vetorial de string de linha "trilhas UCs" foi recortada utilizando como máscara a camada "UCs terrestres", por meio da ferramenta Recortar. 

Em seguida, para permitir análises raster, a camada recortada foi rasterizada. Foi utilizada a ferramenta Proximidade (distância raster) para criar a nova camada raster "distância trilhas". A partir dessa camada foi extraída a média de valores utilizando a ferramenta Estatísticas Zonais. A partir da ferramenta Unir Atributos pelo Valor do Campo da camada "UCs terrestres" com as estatísticas, foi criada a nova "UCs Índice de Acessibilidade Visual". Para melhorar a leitura e representação, foi normalizado o valor da média, a partir da fórmula: 

IAV = 1 - (("mean" - menor "mean")/(maior "mean" - menor "mean"))

Para fins de representação cartográfica, os valores do IDPP foram classificados pelo método dos quartis, agrupados em três classes.]  

- **Resultado e leitura do mapa** — [Para visualizar o resultado dessa etapa, ative o grupo de camadas IAV, que contém a camada UCs Índice de Acessibilidade Visual, com o resultado numérico e a categorização da análise realizada. Essa análise indica a localização das UCs que permitem a melhor visualização das paisagens em seu interior, a partir da proximidade de trilhas oficiais demarcadas. Esses dados podem contribuir para a formulação e execução de políticas públicas, especialmente aquelas relacionadas à atividades de educação ambiental - indicando as unidades que permitem melhor visualização de ecossistemas e paisagens - e de monitoramento - no que tange à necessidade de complemento da infraestrutura de trilha existente para otimizar as atividades.]

### Análise 3 · [Análise da acessibilidade física no interior das unidades de conservação da Ilha de Florianópolis, considerando as trilhas existentes e o ganho acumulado de elevação, através da Regra de Naismith.]

- **Método e parâmetros** — [As análises espaciais foram realizadas no software QGIS, utilizando o sistema de referência espacial SIRGAS 2000 / UTM Zona 22 Sul (EPSG:31982), de forma a garantir a compatibilidade métrica entre as camadas vetoriais utilizadas. A unidade de análise adotada foram as Unidades de Conservação terrestres localizadas na Ilha de Florianópolis, no município de Florianópolis - SC.

Inicialmente, a camadas vetorial de string de linha "curvas de nível" foi recortada utilizando como máscara a camada "ilha de florianópolis", por meio da ferramenta Recortar. A camada recortada foi utilizada para gerar o Modelo Digital de Elevação (MDE), a partir da ferramenta Interpolação TIN, com a resolução de 10 metros. 

Paralelamente, após utilizar a Calculadora de Campo para criar o atributo de comprimento - a partir de $lenght -, foi realizada a operação Densificar por Intervalo na camada "trilhas UCs" - já recortada pela camada das UCs -, utilizando o intervalo de 10 metros, mesma escala do MDE. Então, foi utilizada a ferramenta v.drape para atribuir valor Z à camada das trilhas densificadas, a partir do MDE criado anteriormente. Em sequência, foi utilizada a ferramenta Climb along line sobre a camada de trilhas com valor Z, resultando em uma camada vetorial de trilhas com a informação de ganho acumulado de elevação "climb". 

Como a análise proposta baseia-se no tempo estimado para percorrer a totalidade de trilhas de cada unidade de conservação, foi utilizada a Calculadora de Campo para executar a fórmula da Regra de Naismith:

Tempo (h) = Comprimento(km)/5+Subida Acumulada(m)/600

Com a conversão das unidades de medida e utilizando os campos das camadas:

tempo_h = (("comprimento"/1000)/5)+("climb"/600)

Para somar o tempo estimado para todas as trilhas de uma mesma unidade de conservação, foi utilizada a ferramenta Estatísticas por categoria, utilizando o nome da UC como categoria e extraindo a soma do campo "tempo_h". Com a soma realizada, o próximo passo foi executar a ferramente Unir atributos pelo valor do campo "nome", agregando o campo "sum" para a camada "UCs terrestres".  

Para melhorar a leitura e representação, foi normalizado o valor encontrado para cada UC, a partir da fórmula: 

IAF = 1 - (("sum" - menor "sum")/(maior "sum" - menor "sum"))

Para fins de representação cartográfica, os valores do IAF foram classificados pelo método dos quartis, agrupados em três classes.]  

- **Resultado e leitura do mapa** — [Para visualizar o resultado dessa etapa, ative o grupo de camadas IAF, que contém a camada UCs Índice de Acessibilidade Física, com o resultado numérico e a categorização da análise realizada. Essa análise indica o tempo estimado para percorrer a totalidade das trilhas dentro de cada unidade de conservação, considerando o comprimento e o ganho acumulado de elvação. Esses dados podem contribuir para a formulação e execução de políticas públicas, especialmente aquelas relacionadas à atividades de educação ambiental - indicando a viabilidade de visitação da unidade no tempo disponível - e de monitoramento - orientando a programação de visitas a campo e a implantação de infraestruturas de repouso aos guarda-parques.]

### Análise Síntese · [Análise da atratividade das unidades de conservação da Ilha de Florianópolis para atividades de visitação e educação ambiental, sobrepondo os resultados das análises 1, 2 e 3 do presente estudo.]

- **Método e parâmetros** — [As análises espaciais foram realizadas no software QGIS, utilizando o sistema de referência espacial SIRGAS 2000 / UTM Zona 22 Sul (EPSG:31982), de forma a garantir a compatibilidade métrica entre as camadas vetoriais utilizadas. A unidade de análise adotada foram as Unidades de Conservação terrestres localizadas na Ilha de Florianópolis, no município de Florianópolis - SC.

Para viabilizar a síntese das análises anteriores e oferecer um índice unificado, foi utilizada a ferramenta Unir atributos pelo valor do campo "nome", agregando os índices IDPP, IAV e IAF à camada "UCs terrestres", resultando na nova camada "UCs Síntese". 

Com a finalidade de equalizar os valores dos índices por relevância para a análise espacial global, foi realizada a normalização dos índices, atribuindo pesos diferentes para alcançar o resultado esperado. Visto que o IDPP possui valor máximo 2, ele foi dividido para adequar-se à escala dois demais índices. Uma vez que a existência da diversidade potencial de paisagens só pode ser um fator de atratividade se houver acessibilidade visual, e a acessibilidade visual só é um fator de atratividade se houver diversidade de paisagem, ambos índices devem possuir mesmo peso na análise. A acessibilidade física, por outro lado, constitui um índice independente e de menor relevância, visto que é apenas um fator de viabilidade das atividades, não de atratividade. Portanto, optou-se pela formulação do Índice de Atratividade (IA) da seguinte forma:

IA = (("IDDP" / 2) * 0.4) + ("IAV" * 0.4) + ("IAF" * 0.2)

Para fins de representação cartográfica, os valores do IAF foram classificados pelo método dos quartis, agrupados em três classes.]  

- **Resultado e leitura do mapa** — [Para visualizar o resultado dessa etapa, ative a camada UCs Índice de Atratividade, que representa o resultado numérico e a categorização da análise realizada. Essa análise indica a atratividade das unidades de conservação da Ilha de Florianópolis para a realização e atividades de lazer, educação ambiental e pesquisas relacionadas à paisagens e ecossistemas. Esses dados podem contribuir para a formulação e execução de políticas públicas, especialmente aquelas relacionadas à atividades de educação ambiental e visitação, orientando a manutenção e o aumento de infraestrutura, visando a melhoria das unidades de menores índices e a consolidação das unidades com alta atratividade.]

## Limitações

[A principal limitação desta pesquisa envolve o conceito de paisagem. Por se tratar de análise espacial, com a análise restrita ao interior das UCs, os fatores sociais e culturais são desconsiderados, resultando em uma análise de paisagens restrita à fatores físicos e ambientais. A forte relação com fatores ambientais implica, ainda, na possível obsolescência dos dados, uma vez que unidades fitossômicas e corpos d'água são dinâmicos e podem ter sofrido alterações entre o levantamento dos dados e a análise aqui realizada. Além disso, existe uma limitação relacionada à Regra de Naismith, visto que o valor do ganho acumulado de elevação varia conforme o sentido da trilha e, portanto, o resultado aqui obtido aplica-se somente para o sentido adotado no cálculo. A estimativa de tempo não inclui, também, fatores pessoais do usuário, como condicionamento físico, oferecendo apenas uma estimativa baseada na média.]

## Produtos e créditos

[Fontes dados: Prefeitura de Florianópolis, Colaboradores OpenStreetMap e ESRI World Imagery - dados coletados e processados no âmbito da disciplina SIG, UFPR (2026).]