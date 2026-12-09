# Oito antipadrões para investigar

O harness é o conjunto de instruções, ferramentas, verificações e limites em torno do modelo. Revise cada item pensando na falha concreta que a regra previne.

| Procure | Experimente na cópia | Preserve |
|---|---|---|
| 1. Mandar consultar ou testar de novo depois de cada ação | Checar o resultado final com um teste de aceitação e repetir após uma falha específica | Testes funcionais, estados que podem mudar e verificações exigidas pelo risco |
| 2. Colocar um segundo modelo em cada chamada | Reservar avaliação independente para um marco ou entrega de risco definido | Autorizações, permissões e controles determinísticos em cada ação que os requer |
| 3. Exigir rascunho de raciocínio, tags ou ferramenta de pensar | Pedir decisão, evidências relevantes e incertezas em poucas linhas | Justificativa útil, rastreabilidade factual e trilha de auditoria |
| 4. Fixar uma receita para todo pedido | Dar objetivo, motivo, restrições, exemplos e critério de pronto | Etapas cuja ordem altera dados ou evita incidentes |
| 5. Criar uma ferramenta quase igual para cada ação | Comparar uma interface geral e simples com as ferramentas especializadas | Interfaces restritas que implementam uma fronteira real ou oferecem ganho medido |
| 6. Obrigar passagem por especialista | Delegar quando houver contexto independente, paralelismo útil ou revisão necessária | Escopo, responsabilidades e limites do trabalho delegado |
| 7. Herdar o orçamento de tokens de outro modelo | Medir a tarefa com o modelo atual, mostrar o limite real e anotar saídas truncadas | Teto rígido de custo e critérios de interrupção |
| 8. Usar timeout invisível | Mostrar tempo total, tempo restante e como retomar se o teto chegar | Limite real de execução e cancelamento seguro |

**Ajuste transversal.** Troque ênfase genérica como “seja EXTREMAMENTE cuidadoso” pela condição concreta que exige cuidado. Quando o ambiente oferecer um controle de esforço, compare os níveis com tarefas representativas. Uma palavra em caixa alta também pode destacar uma restrição legítima. A decisão depende da função da regra.

## O que foi medido pela Anthropic

Em um teste experimental de atendimento, o revisor por chamada aumentou o custo médio de 1,81 para 3,42 centavos de dólar por tíquete, cerca de **89%**, sem ganho de acurácia. A nova consulta obrigatória após reembolso ou escalonamento elevou o custo cerca de **23%**. A busca delegada por obrigação elevou cerca de **55%**, e uma instrução genérica de cuidado elevou cerca de **11%**. Cada intervenção teve sua própria linha de base.

Com orçamento indicativo de 6 mil tokens, o modelo resolveu **37 dos últimos 90 tíquetes (41%)**. Com orçamento indicativo de 40 mil, resolveu **90 de 90**. O recorte reúne os cinco últimos tíquetes de cada um dos 18 turnos. Na média de oito antipadrões inseridos e medidos individualmente, as auditorias reduziram o custo por tíquete de 2,23 para 1,72 centavos de dólar, cerca de **23%**, e a acurácia passou de 99,1% para 99,9%. Use esses números para formular hipóteses locais.

[Unhobbling agent harnesses, Claude Code, 8 de dezembro de 2026](https://claude.dev/blog/unhobbling-agent-harnesses/)

## Um prompt para copiar

> Audite em modo somente leitura as instruções, ferramentas e rotinas aplicáveis a este projeto. Informe o escopo e cite arquivo e linha sem reproduzir dados privados. Procure verificações repetidas, revisores em cada ação, raciocínio roteirizado, processos rígidos, ferramentas sobrepostas, delegação obrigatória, limites de tokens inadequados, prazos invisíveis e ênfase genérica. Por achado, descreva a falha que a regra tenta evitar, a evidência de desperdício, uma alternativa candidata, o risco e como testar. Preserve permissões, confirmações, validações funcionais e limites documentados. Termine com o que foi observado, o que é hipótese e o que depende de medição. Devolva somente o relatório, sem aplicar nenhuma mudança.

## Exemplo de reescrita

Original: “SEMPRE confira os dados duas vezes, delegue toda busca e siga a sequência completa.”

Candidata: “Entregue um relatório com cada fato sustentado pelo registro correspondente. Confira o resultado com o critério de aceite. Se houver falta ou divergência, cite o campo e investigue esse ponto. Peça aprovação antes de executar ações externas ou destrutivas.”

## O que revisar no seu catálogo de skills

- Uma descrição serve para reconhecer quando abrir a skill. Deixe nela o gatilho e o escopo, e leve instruções de execução para o corpo.
- Confira se os caminhos citados ainda existem e se duas skills competem pela mesma tarefa.
- Mova lições de um fluxo para a documentação que ele carrega. Para uma regra invariável, compare um teste determinístico com uma lembrança inserida em todas as sessões.
- Se o procedimento for igual em todas as execuções, experimente automatizar o trecho previsível com código e deixar o agente nas decisões que dependem do caso.
