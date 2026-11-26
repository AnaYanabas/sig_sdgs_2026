# Trabalhos finais de SIG e ODS | UFPR 2026

Disciplina de SIG / Análises Espaciais · Engenharia Cartográfica e de Agrimensura / PPGs em Planejamento Urbano e Ciências Geodésicas

Neste repositório estão os trabalhos finais que usam análises espaciais para investigar questões relacionadas aos Objetivos de Desenvolvimento Sustentável (ODS).

**Repositório da turma:** [LabgeolivreUFPR/sig_sdgs_2026](https://github.com/LabgeolivreUFPR/sig_sdgs_2026). Consulte o enunciado da disciplina para prazo, número de análises, critérios de avaliação e eventuais anexos.

## Comece por aqui

| Se você quer… | Abra… |
| --- | --- |
| Criar sua conta e enviar uma entrega pelo navegador | [Guia de entrega no GitHub (PDF)](docs/Guia_entrega_SIG_2026.pdf) |
| Ver como fica um trabalho preenchido | [Exemplo comentado: acesso a um parque](exemplo-ods11-acesso-a-parque/README.md) |
| Abrir o mapa interativo do exemplo | [Mapa do exemplo no GitHub Pages](https://labgeolivreufpr.github.io/sig_sdgs_2026/exemplo-ods11-acesso-a-parque/) (disponível após a publicação) |
| Começar a escrever o README da sua equipe | [Modelo de README para copiar](modelos/README_trabalho.md) |

## O que colocar na pasta da equipe

Crie **uma pasta por equipe** com o número do ODS e um nome curto do projeto, em minúsculas, sem espaços nem acentos, como `ods11_acesso-a-parques`. Equipes com o mesmo ODS podem usar nomes de projeto diferentes.

```text
ods11_acesso-a-parques/
├── README.md       ← identificação, análises, resultados, fontes e link para o mapa
├── index.html      ← página inicial do mapa, exportada pelo qgis2web
├── css/            ← mantenha as subpastas geradas na exportação
├── js/
├── data/
└── legend/
```

As subpastas variam conforme a exportação. Mantenha **todos os arquivos e subpastas** gerados pelo qgis2web dentro da pasta da equipe. Deixe `README.md` e `index.html` no mesmo nível. Inclua os outros produtos conforme o enunciado.

No `README.md`, explique a pergunta espacial, a ligação com o ODS, as fontes e datas dos dados, os métodos e seus parâmetros, o que cada resultado mostra e as limitações da análise. Use links relativos para produtos na própria pasta e preencha o link público do mapa com o nome exato da pasta.

## Como enviar

1. Escolham **uma pessoa da equipe** para fazer o envio. Ela cria ou acessa sua conta no GitHub e faz um **fork** do repositório da turma.
2. A pessoa abre o **próprio fork** no navegador e usa **Add file → Upload files**. Arrasta a pasta descompactada da equipe e salva com **Commit changes**. Confere se o `index.html` e as subpastas chegaram ao lugar certo.
3. Abre **um pull request (PR) por equipe**, do fork para a branch `main` do repositório da turma. Na aba **Files changed**, confere se aparecem somente os arquivos da própria equipe. Guarda o link do PR no repositório da turma.
4. Se precisar corrigir, atualize os arquivos na mesma branch do fork. O PR aberto será atualizado. Depois que a equipe docente incorporar a entrega e o GitHub Pages publicar, teste o link do mapa em uma aba anônima.

O endereço público segue o formato `https://labgeolivreufpr.github.io/sig_sdgs_2026/nome-da-pasta/`. O mapa pode retornar 404 enquanto a entrega aguarda publicação.

## Antes de abrir o pull request

- [ ] Abri o `index.html` localmente e testei a legenda, as camadas e os pop-ups utilizados.
- [ ] Conferi nomes, fontes, resultados e limitações no README.
- [ ] Conferi a pasta e os arquivos após o upload, inclusive maiúsculas e minúsculas nos caminhos.
- [ ] Revisei o que pode ficar público, incluindo os atributos das camadas exportadas. Retirei dados pessoais desnecessários e dados sem autorização de redistribuição.

## Trabalhos de 2025 para consultar

- [Exemplo de 2025](https://github.com/LabgeolivreUFPR/sig_sdgs_2025/tree/main/sdg00_exemplo) — consulte a estrutura da exportação e [abra o mapa](https://labgeolivreufpr.github.io/sig_sdgs_2025/sdg00_exemplo/).
- [ODS 04 · Educação de qualidade](https://github.com/LabgeolivreUFPR/sig_sdgs_2025/tree/main/sdg04_educacao_de_qualidade) — veja como o autor organizou três análises e [abra o mapa](https://labgeolivreufpr.github.io/sig_sdgs_2025/sdg04_educacao_de_qualidade/).
- [ODS 11 · Acessibilidade cicloviária](https://github.com/LabgeolivreUFPR/sig_sdgs_2025/tree/main/sdg11_cidades_sustentaveis) — veja como o autor detalhou parâmetros e fontes e [abra o mapa](https://labgeolivreufpr.github.io/sig_sdgs_2025/sdg11_cidades_sustentaveis/).
