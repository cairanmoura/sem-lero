---
name: sem-lero-cairan
description: Revisão final de qualquer texto em português do Brasil (posts e legendas de Instagram, matérias, roteiros de vídeo, documentos, e-mails, README) para tirar os vícios de texto de IA sem mexer em nenhum fato. Use depois de escrever ou antes de entregar qualquer prosa em pt-BR, em qualquer projeto. Complementa a skill zero-lero.
---

# Sem lero (padrão do Cairan)

Criada por Cairan Moura ([cairanmoura](https://github.com/cairanmoura)). Vale em qualquer projeto. A seção de redes sociais são as preferências do autor: ajuste às suas.

**De onde vem cada parte:**
- **Padrões de vício:** a skill [Zero-Lero](https://github.com/ViniciusStanula/Zero-Lero), instalada junto, na pasta vizinha `../zero-lero/` (MIT). É a única medida em corpus de português do Brasil; leia `references/frases.md` e `references/estruturas.md` dela quando precisar do detalhe.
- **Trava factual e lista de mudanças:** `humanizar` (fabricioctelles, Apache 2.0) e `blader/humanizer` (MIT).
- **Regras de redes sociais:** preferências do autor.

Não serve para burlar detector de IA. Serve para o texto ler bem e continuar fiel à fonte.

**Precedência:** fatos da fonte > regras do projeto (`AGENTS.md`, `CLAUDE.md`, guia de voz do cliente) > esta skill > Zero-Lero.

## 1. Trava factual (antes de mexer em qualquer frase)

Liste os itens abaixo no original. Depois da revisão, confira que todos continuam lá, iguais.

- **Números, datas, anos, valores e unidades.** Inclui o ano de dados recentes ("dados do Censo de 2010").
- **Nomes:** de pessoas, lugares, empresas, instituições, obras e leis.
- **Citações entre aspas:** ficam intactas, com a grafia original (inclusive a de época). Não aplique nenhuma regra dentro de citação documental. A regra 12 da Zero-Lero, que manda olhar dentro das aspas, vale só para citação inventada.
- **Grau de certeza:** "pode ter sido", "segundo X", "estima-se" continuam incertos. Hipótese não vira fato, nem fato vira hipótese.
- **Compromissos e condições:** prazos, preços, garantias, obrigações.
- **Créditos e legendas de imagem:** pessoa, fonte e ano.

Se a contagem mudar, a revisão falhou. Volte ao original.

## 2. Nada de detalhe inventado

A regra "seja específico" da Zero-Lero pede dado, exemplo e nome. O dado só pode vir da fonte do texto. Se faltar, corte a frase vaga ou marque `[DADO NECESSÁRIO]` num rascunho. Nunca complete com número, data, nome ou estudo que não está na fonte.

## 3. O que corta (resumo da Zero-Lero, ajustado)

- **Anúncio de importância:** "vale lembrar", "é importante destacar", "não é à toa que", "um verdadeiro", "faz toda a diferença". Afirme o fato.
- **Contraste telegrafado:** "não é só X, é Y", "mais do que X, é Y", "X. Não Y.". Afirme Y.
- **Gerúndio pendurado no fim da frase:** ", garantindo...", ", marcando para sempre...". Corte ou diga a consequência concreta.
- **Gerundismo:** "vamos estar enviando" vira "vamos enviar".
- **Molduras:** "Nos dias de hoje", "Ao longo da história", "No mundo atual", "Em resumo", "Em suma". **Exceção:** data que é notícia é o lide, não moldura ("Em 6 de maio de 1940, a Câmara registrou...").
- **Conectivos em cadeia:** "Além disso", "Dessa forma", "Por fim" em sequência. A frase se liga sozinha.
- **Fecho moral ou motivacional:** "uma história que merece ser lembrada", "pense nisso". Termine no fato mais forte.
- **Ritmo de metrônomo:** parágrafos todos do mesmo tamanho, toda seção fechando em frase de efeito. Misture longo e curto.
- **Registro errado para o público:** juridiquês, academiquês ou corporativês para leitor leigo.
- **Travessão:** é legítimo em pt-BR. Só incomoda quando vira tique em toda frase.

## 4. Redes sociais (Instagram e afins)

- **Sem emojis**, nem nas peças nem na legenda, salvo pedido expresso do projeto.
- **Gancho da 1ª linha:** permitido, com um fato concreto e surpreendente. Não vale pergunta retórica ("Você sabia que...?"), "o que ninguém te conta" nem "prepare-se".
- **Chamada no fim:** "Arraste para ler" e "link na bio" são funcionais. Use um pedido só, sem empilhar curtir, salvar e compartilhar.
- **Título de lâmina ou slide:** diz o fato, não o anuncia ("A igreja que o fogo poupou", não "Um capítulo marcante").
- **Hashtags:** de 3 a 5, no fim.

## 5. Entrega

Junto do texto revisado, entregue uma lista curta de mudanças para o autor contestar, no formato "antes → depois", com o motivo em 3 a 6 palavras. Pule as triviais.

Faça uma última leitura em voz alta. Se soar como locutor de comercial, coach de LinkedIn ou discurso de formatura, ainda tem lero.
