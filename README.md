# Prompt sem desperdício

[Guia em português](guia/) · [English](README.en.md) · [Español](README.es.md)

## O que é

Um kit para quem usa Claude Code ou Codex e quer descobrir quais instruções geram trabalho repetido. Você recebe exemplos de reescrita, um pedido de auditoria, um inventário em Python e um modelo de comparação antes e depois. O inventário funciona localmente com arquivos escolhidos por você e a biblioteca padrão do Python.

- [Dicas e prompt para copiar](DICAS.md)
- [Auditoria demonstrada no ambiente INEMA](AUDITORIA.md)
- [Construir e medir do zero](PLAYBOOK.md)
- [Planilha de comparação](kit/comparacao.csv)

## Instalação técnica

Python 3.9 ou posterior. Execute na pasta deste repositório:

```bash
python3 kit/auditar.py exemplos/CLAUDE.md
python3 kit/auditar.py ~/.claude/CLAUDE.md /caminho/do/projeto/CLAUDE.md
```

Selecione somente os arquivos que você pretende analisar. O programa devolve tamanhos, hashes e números de linha de possíveis sinais. A leitura humana decide se há excesso. A CLI escreve em stdout e ninguém precisa fornecer uma chave. O relatório pode revelar o caminho dos arquivos. Resuma os resultados antes de compartilhar.

## O processo, do início ao fim

1. 🧠 Escolha uma tarefa representativa e anote o que ela precisa entregar.
2. ⚙️ Rode `python3 kit/auditar.py arquivo.md` e examine somente as linhas relevantes.
3. 🧠 No Claude Code atualizado, use `/doctor prompt-audit` na sessão do projeto. Peça somente o diagnóstico e rejeite edições. Em um agente próprio construído com Claude Platform, `/claude-api prompt-audit` examina prompts e descrições de ferramentas e `/claude-api harness-audit` examina a implementação ao redor do modelo.
   No ambiente auditado, a primeira tentativa excedeu o prazo e a segunda retornou um relatório. O inventário local e o pedido de DICAS.md permitem seguir com o diagnóstico.
4. 🧠 Escolha uma hipótese, reescreva uma regra em uma cópia e use a mesma entrada nas duas versões.
5. ⚙️ Preencha `kit/comparacao.csv` com todas as tentativas. Compare acertos, tempo, chamadas e consumo por resultado aprovado. Use a medição disponível no seu plano ou no seu ambiente.
