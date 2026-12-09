# Da pasta vazia ao primeiro diagnóstico

## Prepare a bancada

Crie uma pasta e leve para ela apenas cópias dos arquivos de instrução relevantes. Use um exemplo com resposta esperada. Para experimentar o kit imediatamente, use `exemplos/CLAUDE.md`.

```text
kit/auditar.py         inventário de arquivos e pistas
kit/comparacao.csv     planilha de tentativas
exemplos/CLAUDE.md     amostra controlada
DICAS.md              catálogo e prompt de auditoria
AUDITORIA.md          demonstração em leitura
```

```bash
python3 kit/auditar.py exemplos/CLAUDE.md > inventario-a.json
```

**Saída esperada.** Um array JSON com bytes, linhas, SHA-256 e categorias de pistas. A amostra deve sinalizar ênfase, revisor e delegação. Compare os hashes da configuração real antes e depois se quiser comprovar que a inspeção foi somente leitura.

## Faça o teste

```text
Tarefa + critério de pronto
        ↓
Regra original (A) ──→ execuções + métricas
Regra candidata (B) ─→ execuções + métricas
        ↓
Qualidade, tempo e custo por resultado aprovado
```

Mantenha modelo, nível de esforço, ferramentas e dados iguais. Mude uma parte por vez. Faça várias tentativas de cada variante em ordem alternada e registre o estado do cache quando for possível. Guarde erros e resultados parciais. Uma versão que para cedo pode gastar menos justamente por realizar menos.

### Como decidir

- Taxa de aprovação = aprovados / tentativas.
- Tokens por resultado aprovado = tokens de todas as tentativas / aprovados. Calcule somente com dados completos e pelo menos uma aprovação. Registre separadamente a origem dos tokens, incluindo cache quando disponível.
- Custo por resultado aprovado = custo das tentativas / aprovados, quando a cobrança é observável. Consumo de assinatura, tokens e dólares são indicadores distintos.
- Compare duração e número de chamadas. Qualidade e exigências de segurança são critérios de aceite.
- Se a candidata vencer no conjunto representativo, proponha a adoção restrita ao projeto e conserve uma cópia para reversão.
