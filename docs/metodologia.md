# Metodologia preliminar

Versão 0.1.0 — 06/12/2026. Protocolo sujeito à auditoria das fontes.

## Pergunta
Como evoluíram a resistência, a força ofensiva e a eficiência energética das cartas físicas de Pokémon TCG?

## Escopo
Cartas em inglês, desde as primeiras expansões ocidentais até o último lançamento coberto na data de extração. Incluir promoções jogáveis, identificando-as; excluir Treinadores, Energias, cartas exclusivamente digitais e TCG Pocket. Marcar anos incompletos. Não confundir data de lançamento de uma impressão com estreia de uma mecânica.

## Hipóteses
H1: HP aumentou. H2: dano acompanhou HP. H3: dano por energia aumentou. H4: mudanças de mecânicas coincidem com rupturas. H5: tendências variam por estágio. H6: regras especiais alteram a trajetória. H7: tendências persistem dentro da mesma espécie. São hipóteses, não resultados.

## Unidades e métricas
- Impressão: identificador da fonte, coleção, número e data. Preservar todas na camada bruta.
- Carta mecanicamente distinta: consolidar variantes estéticas e reimpressões somente após validar assinatura de regras, estágio, HP, tipos, habilidades, ataques, fraqueza, resistência e recuo. Registrar primeira ocorrência observada e manter vínculo com impressões.
- Ataque: posição e identificador da carta; preservar texto, dano original e custo.
- HP: mediana, P90, P95 e distribuição por ano e estágio.
- Dano fixo: analisar valores numéricos sem operadores, sinalizando efeitos adicionais que possam modificar dano ou custos. Dano condicional (+, ×, −), ausência de dano impresso e valores inválidos são categorias separadas. Não imputar zero a dados ausentes.
- Eficiência nominal: dano fixo dividido pelo número de símbolos de energia exigidos, apenas com custo positivo conhecido. Ataques gratuitos serão reportados à parte. Não equivale a energia descartada nem ao custo real em turnos.
- Risco/recompensa: HP por prêmio nominal concedido no nocaute, apenas quando a regra puder ser identificada; efeitos situacionais são limitações.
- Índices separados: 100 × estatística do período / estatística do período-base. Fixar período-base após verificar cobertura e denominadores positivos. Não combinar dimensões arbitrariamente.

## Estratégia analítica
Comparar impressões e primeiras ocorrências; segmentar por estágio, era e família mecânica. Reportar tamanho de cada grupo e cobertura dos campos. Comparar espécies presentes em múltiplos períodos para reduzir efeito de composição, sem inferir causalidade. Não tratar ataques da mesma carta como observações independentes em testes inferenciais. Avaliar sensibilidade à inclusão de promoções, reimpressões e ataques condicionais.

## Limitações
Atributos impressos não medem força competitiva efetiva: habilidades, sinergias, regras de evolução, efeitos, disponibilidade de energias e formato influenciam partidas. Cobertura de fontes e classificação de regras devem ser auditadas. Imagens e marcas de terceiros não estão abrangidas pela licença do código.
