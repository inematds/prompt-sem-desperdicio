# Auditoria de leitura no ambiente INEMA

Foram inspecionados os arquivos de instrução e o índice de memória acessíveis na sessão, envolvendo Claude Code e Codex no projeto WiFi. As medições abaixo são tamanhos em disco. A quantidade de texto injetada na sessão pode variar com o cliente, as ferramentas e as leituras que o agente faz.

| Arquivo (papel) | Bytes | Linhas |
|---|---:|---:|
| Instruções globais do Claude Code | 19.762 | 123 |
| Instruções globais do Codex | 21.562 | 136 |
| Entrada de regras do projeto | 1.086 | 10 |
| Instruções do projeto | 10.628 | 115 |
| Índice de memória do projeto | 18.836 | 176 |
| Total | **71.874** | **560** |

## O que apareceu

- **Política em duas camadas.** A regra de revisão independente aparece nas duas instruções globais. Há documentação de precedência. A cópia pode ajudar clientes diferentes a seguir o mesmo padrão, e a sessão atual solicita também a leitura do original. Meça quantas vezes a mesma política entra no contexto de uma tarefa comum.
- **Revisão com escopo amplo.** A regra é um candidato para testar uma distinção entre entrega pública, revisão técnica exigida e tarefa interna de baixo risco. O inventário confirma a redação duplicada. A frequência de acionamento e seu efeito no custo ainda precisam de comparação controlada.
- **Ênfase.** Foram marcadas seis linhas de ênfase em cada instrução global pela busca de termos em caixa alta. Leia o contexto antes de tratar um termo como excesso. Várias dessas regras protegem autorizações e limites reais.
- **Tempo.** As duas instruções globais mencionam limites de execução. A visibilidade do tempo restante durante o trabalho exige observar uma execução. Isso ficou fora da inspeção estática.

## O que o comando oficial apontou

A segunda execução do `/doctor prompt-audit /caminho/do/projeto` no Claude Code 2.1.340, com Sonnet 5.5, entregou um parecer para a pasta WiFi. Usamos modo de planejamento, sem ferramentas de edição disponíveis. A primeira tentativa excedeu o prazo de 150 segundos. A segunda usou prazo maior e o modelo explícito. O parecer ficou no ambiente local.

- Há duas frases de estado datadas no guia do projeto. Ambas existem e poderiam ser substituídas por um apontador para o documento que acompanha o estado. O parecer não checou se os estados já mudaram.
- Uma nota de sessão antiga fica dentro da pasta de trabalho do agente. Confirmamos que o arquivo existe. Antes de arquivar, seria preciso verificar se alguma rotina ainda o consulta ou carrega.
- Uma amostra das primeiras linhas do histórico de lições mistura regras duráveis e relatos de incidentes. Vale testar carregar a regra perto da rotina e abrir o histórico quando ele for necessário.

O parecer se restringiu à pasta do projeto e inclui pistas, não medições de custo. O inventário local cobriu também as instruções globais e o índice de memória. Os hashes SHA-256 dos cinco arquivos inventariados foram iguais antes e depois. A auditoria não executou o A/B nem mediu economia na assinatura.

## O próximo teste

Em cópias das instruções, compare revisão independente para qualquer entrega com revisão exigida para entregas públicas ou tarefas cujo critério de aceite demande parecer externo. Use tarefas públicas e de baixo risco, mantenha as permissões e compare qualidade, consumo e tempo por resultado aprovado.
