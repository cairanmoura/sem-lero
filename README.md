# Sem lero

Skill para o Claude Code que revisa texto em português do Brasil: tira os vícios de texto de IA e não mexe em nenhum fato. Serve para posts, legendas, matérias, roteiros, documentos, e-mails e README. Não serve para burlar detector de IA.

## O que vem no pacote

| Skill | O que faz |
| --- | --- |
| `sem-lero-cairan` | A revisão final: confere números, nomes, datas e citações antes e depois, corta o lero e lista o que mudou |
| `zero-lero` | O catálogo de vícios medido em corpus de português do Brasil, usado pela primeira |

## O que a `sem-lero-cairan` acrescenta à Zero-Lero

Ela não copia o catálogo de vícios: usa o da Zero-Lero e acrescenta uma camada por cima.

| `sem-lero-cairan` | Zero-Lero sozinha |
| --- | --- |
| Trava factual: lista números, datas, nomes, citações, grau de certeza e créditos antes e confere depois | Diz para nunca alterar fato, número, nome ou compromisso, sem roteiro de conferência |
| Proíbe inventar detalhe: se faltar dado, corta a frase ou marca `[DADO NECESSÁRIO]` | Pede para ser específico |
| Citação documental fica intacta, com a grafia de época | Manda aplicar as regras também dentro de aspas |
| Data que é notícia pode abrir o texto | Corta abertura com moldura de tempo |
| Regras para Instagram: sem emojis, gancho com fato, 3 a 5 hashtags | Não tem seção própria de Instagram |
| Entrega uma lista "antes → depois" para o autor contestar | Dá uma nota de 1 a 10 por dimensão |
| Define quem manda: fatos da fonte, regras do projeto, esta skill e, por último, a Zero-Lero | Diz que o guia de voz do cliente ou do autor vence |

Limites: quem confere os fatos é o próprio Claude, sem checagem automática, e não medimos se o texto sai melhor do que só com a Zero-Lero.

## Como instalar

No terminal, um comando de cada vez:

```
claude plugin marketplace add cairanmoura/sem-lero
claude plugin install sem-lero@sem-lero
```

Depois abra uma sessão nova.

Sem GitHub, a partir do arquivo ZIP: copie as duas pastas de dentro de `skills/` para `~/.claude/skills/` (no Windows, `C:\Users\SEU-USUARIO\.claude\skills\`).

## Como usar

Peça "revise este texto com a sem-lero-cairan". Para valer sempre, acrescente ao seu `~/.claude/CLAUDE.md`:

```
Todo texto em português do Brasil que eu for ler ou publicar passa pela skill sem-lero-cairan antes de ser entregue.
```

A seção 4 da skill (redes sociais) traz as preferências do autor, como não usar emojis. Mude à vontade.

## Créditos

- [Zero-Lero](https://github.com/ViniciusStanula/Zero-Lero), de Vinicius Stanula (MIT), copiada em `skills/zero-lero/` a partir do commit `790d5bb`, sem o histórico do Git.
- A trava factual e a lista de mudanças partem das ideias de `humanizar`, de [fabricioctelles/skills](https://github.com/fabricioctelles/skills) (Apache 2.0), e de [blader/humanizer](https://github.com/blader/humanizer) (MIT).
