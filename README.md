# A inflação do poder no Pokémon TCG

> Laboratório de Dados — O mundo, em dados.

Análise histórica da evolução do poder das cartas físicas de Pokémon TCG. Projeto independente de Rodrigo Scalioni, integrante do [Laboratório de Dados](https://rodrigo.eng.br).

## Objetivo

Investigar se HP, dano, eficiência energética e resistência por carta de prêmio mudaram ao longo do tempo, considerando estágios evolutivos, regras especiais e reimpressões. Não pressupomos que exista inflação de poder: essa é a hipótese a investigar.

## Documentação

- [Metodologia preliminar](docs/metodologia.md)
- [Protocolo de auditoria das fontes](docs/auditoria_fontes.md)

## Arquitetura planejada

Python, Pandas e DuckDB; dados brutos versionados por referência à fonte (Bronze), dados tratados em Parquet (Silver) e agregações analíticas (Gold). A publicação será integrada ao site principal em Astro. A implementação ainda não foi iniciada.

## Roteiro

- [x] Definição do tema e escopo
- [x] Protocolo metodológico preliminar
- [x] Criação do repositório
- [ ] Auditoria das fontes e definição da base principal
- [ ] Extração e tratamento
- [ ] Testes de qualidade
- [ ] Análise exploratória e investigação estatística
- [ ] Indicadores e visualizações
- [ ] Revisão e publicação

## Reprodutibilidade

As instruções de execução serão adicionadas com o pipeline. As fontes serão fixadas por commit e os arquivos utilizados terão hashes registrados. Ainda não há resultados analíticos.

## Licenciamento

Código e documentação técnica sob licença [MIT](LICENSE). Conteúdo editorial e infográficos autorais: direitos reservados, salvo indicação contrária. Dados, marcas e imagens de terceiros permanecem sujeitos às condições de seus respectivos titulares. Projeto independente, sem afiliação oficial com Pokémon.
