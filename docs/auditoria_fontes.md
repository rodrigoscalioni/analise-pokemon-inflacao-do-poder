# Protocolo de auditoria das fontes

Status: planejada; nenhuma contagem ou conclusão empírica foi produzida.

## Candidatas
- https://github.com/PokemonTCG/pokemon-tcg-data — catálogo histórico em JSON.
- https://github.com/tcgdex/cards-database — fonte alternativa e validação cruzada.
- https://pokeapi.co/ — identificação de espécies, se necessário.
- https://www.pokemon.com/ — referência de regras e lançamentos.

## Procedimento
1. Verificar licença, atribuição e restrições separadamente para código, dados, textos e imagens.
2. Fixar commit de cada fonte, registrar data UTC de extração, URL e SHA-256 dos arquivos utilizados.
3. Inventariar coleções, datas, cartas por ano e categoria, idioma e horizonte temporal.
4. Medir unicidade de IDs, integridade referencial entre cartas e coleções, datas inválidas e campos ausentes.
5. Para Pokémon, medir cobertura de HP, estágio, regras especiais, ataques, dano e custo; classificar valores não interpretáveis sem descartá-los silenciosamente.
6. Comparar amostras estratificadas entre fontes por era, incluindo promoções, variantes e casos condicionais. Registrar divergências e critérios de resolução.
7. Avaliar lacunas históricas e atualidade da cobertura, inclusive ano corrente incompleto.
8. Emitir relatório JSON reproduzível e resumo em Markdown com denominadores, resultados, exceções e decisão justificada sobre a fonte principal.

## Critério de avanço
Não iniciar conclusões editoriais antes de documentar cobertura, limitações e direitos de uso. Não publicar imagens ou bases integrais sem autorização ou licença aplicável. Limiares de qualidade serão definidos antes da transformação definitiva, após inspeção do esquema.
