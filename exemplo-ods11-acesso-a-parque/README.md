# Acesso a um parque de bairro

**Equipe:** exemplo didático da disciplina de SIG / Análises Espaciais, UFPR  
**ODS 11:** Cidades e comunidades sustentáveis · [Meta 11.7](https://brasil.un.org/pt-br/sdgs/11)  
**Área de estudo:** bairro fictício · dados simulados  
**Mapa interativo:** [Abrir mapa no GitHub Pages](https://labgeolivreufpr.github.io/sig_sdgs_2026/exemplo-ods11-acesso-a-parque/) · [Arquivo de entrada da exportação](index.html)

## Pergunta e ligação com o ODS

Quais pontos de partida ficam a até 1 km da entrada de um parque? A resposta muda quando medimos o percurso pelas ruas? A meta 11.7 trata, entre outros aspectos, do acesso a espaços verdes públicos. Usamos a distância a pé como uma dimensão desse acesso.

## Dados

| Camada | Fonte | Uso na análise |
| --- | --- | --- |
| Entrada do parque e pontos A, B, C e D | Dados simulados para a disciplina, 2026 | Destino e origens da comparação |
| Rede de ruas e barreira | Traçado simulado para a disciplina, 2026 | Caminhos permitidos e contexto para interpretar os desvios |
| Buffer e percursos | Derivados dos dados simulados, 2026 | Comparação entre distância em linha reta e distância pela rede |

## Métodos e resultados

### Distância em linha reta e pela rede de ruas

1. No QGIS, usamos um sistema de referência projetado em metros (SIRGAS 2000 / UTM 22S, EPSG:31982). Geramos um **buffer de 1.000 m** em torno da entrada e medimos a distância em linha reta de cada origem até ela.
2. Para as mesmas origens, calculamos no QGIS o **caminho mais curto pela rede** até a entrada. Os trechos são bidirecionais e seu custo é o comprimento em metros. A rede não atravessa a barreira. Adotamos 1.000 m como limiar para os dois cenários didáticos.

| Ponto | Linha reta | Pela rede | Classificação |
| --- | ---: | ---: | --- |
| A | 200 m | 200 m | Dentro do limiar pelos dois métodos |
| B | 600 m | 2.000 m | Dentro do limiar apenas em linha reta |
| C | 2.200 m | 3.600 m | Fora do limiar pelos dois métodos |
| D | 1.415 m | 1.950 m | Fora do limiar pelos dois métodos |

O buffer inclui **dois dos quatro pontos**, enquanto o critério pela rede inclui **um**. No mapa, clique no **ponto B** para comparar as distâncias, depois ligue a camada **Percurso do ponto B**. B está dentro do buffer, mas a rota contorna a barreira e chega a 2.000 m. Desligue o buffer para destacar o percurso.

## Limitações

Os quatro pontos são fictícios e não representam a população de um bairro. O limiar é uma escolha para o exercício. O cálculo usa somente distância e não inclui declividade, condições das calçadas, travessias, horários de funcionamento ou segurança.

## Exportação

O projeto foi exportado com **qgis2web → Leaflet**. As condições de distribuição dessas ferramentas estão nas licenças do [qgis2web](LICENSE-qgis2web.txt) e do [Leaflet](LICENSE-Leaflet.txt). O arquivo `index.html` usa os arquivos das subpastas ao lado dele. Para testar localmente, baixe e extraia a pasta completa e abra o `index.html` no navegador.

Este exemplo ilustra como documentar uma comparação. Para sua entrega, desenvolva e descreva as análises solicitadas no enunciado da turma. Use o [modelo de README](../modelos/README_trabalho.md) para organizar seu próprio texto.
