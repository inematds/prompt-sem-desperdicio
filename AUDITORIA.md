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

O comando oficial `/doctor prompt-audit` foi tentado no Claude Code 2.1.340 em modo de planejamento, com ferramentas de edição indisponíveis. A tentativa não retornou relatório em 150 segundos. Os achados aqui vêm do inventário local e da leitura das regras. A auditoria não executou o A/B nem mediu economia na assinatura.
Os hashes SHA-256 dos cinco arquivos conferidos antes e depois foram idênticos.

## O próximo teste

Em cópias das instruções, compare revisão independente para qualquer entrega com revisão exigida para entregas públicas ou tarefas cujo critério de aceite demande parecer externo. Use tarefas públicas e de baixo risco, mantenha as permissões e compare qualidade, consumo e tempo por resultado aprovado.
