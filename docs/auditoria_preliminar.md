# Auditoria preliminar — 06/12/2026

## Versões observadas
- [Pokémon TCG Data](https://github.com/PokemonTCG/pokemon-tcg-data/tree/90f27d0e14cefe48ccb2b8922a7a356b2fcf0072), commit de 08/11/2026 UTC. Projeto legado; API com encerramento anunciado para 01/03/2027. Não localizado LICENSE na raiz.
- [TCGdex](https://github.com/tcgdex/cards-database/tree/444a7c98bb27f7b3c70515c299fdb7f87941bb39), commit de 06/12/2026 UTC. LICENSE MIT presente; direitos de terceiros continuam pendentes de avaliação.

## Inventário Pokémon TCG Data
Arquivo sets/en.json: 177 registros, soma do campo total = 20.671 (todas as categorias, não contagem efetiva de cartas). Datas extremas: 09/01/1999 (base1) e 06/11/2026 (me6).
Amostra dos arquivos cards/en/base1.json e cards/en/me6.json:
| Campo | base1 | me6 |
|---|---:|---:|
| Registros | 102 | 141 |
| supertype Pokémon | 69 | 114 |
| Pokémon com HP preenchido | 69 | 114 |
| Ataques de Pokémon | 114 | 164 |

Método: contagem de registros JSON, filtro por supertype igual a Pokémon, presença de HP não vazio e soma dos comprimentos dos arrays attacks. Não foram validados todos os valores nem a cobertura global.

## TCGdex
Estrutura de origem em TypeScript (data/), com coleções e cartas separadas; inclui TCG Pocket, a excluir. Inspeção de data/Base/Base Set.ts e data/Base/Base Set/4.ts mostra data da coleção, nome localizado, HP, estágio, ataques, custos, efeitos e variantes. Charizard base1-4 apresenta HP 120, ataque Fire Spin de dano 100 e quatro símbolos de energia nas duas fontes. O descarte adicional de duas energias está descrito no texto do ataque. A concordância de um registro não prova qualidade geral.

## Decisão provisória
TCGdex é candidato preferencial pela manutenção e licença declarada; Pokémon TCG Data é candidato a referência histórica e possui JSON diretamente consumível. Avaliar custo de exportação estruturada do TCGdex e completude antes de escolha definitiva. Não interpretar TypeScript com regex improvisada.

## Pendências
Inventário integral TCGdex, contagem efetiva de cartas de ambas as fontes, qualidade por era, divergências, direitos de uso, hashes SHA-256 e pipeline reproduzível. O ambiente de execução local desta sessão não resolveu github.com; as amostras foram obtidas via conector GitHub, não por clone local. Nenhum resultado de inflação foi calculado.
