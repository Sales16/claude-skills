---
name: resolver-review
description: Resolve os comentários de review pendentes no PR de uma issue do Jira — lê a descrição do PR, a issue (com comentários) e todas as threads não resolvidas, analisa cada comentário separadamente no código (verificando empiricamente quando dá, como mutação para "esse teste não testa nada"), diz se ele procede, com cenário e fix proposto, e só aplica os fixes que o dev aprovar. Use quando pedirem /resolver-review, "resolve os comentários do PR", "trata o review", "vê os comentários pendentes do PR" ou "analisa o review do PR".
argument-hint: "[ISSUE-KEY]"
---

# Resolver review do PR

Objetivo: para cada comentário de review pendente, dizer se ele procede, com evidência, e propor um fix concreto. Um comentário de review é uma afirmação a verificar, não uma ordem: revisor (humano ou bot) também erra.

**Responda sempre em português (pt-BR).** Termos técnicos, nomes de API, código e mensagens de erro ficam no original.

Fluxo: chave → PR → contexto → comentários pendentes → análise de cada um → resumo → aprovação → aplicação → respostas no PR (opcional).

## Regras invioláveis

- **Nenhum arquivo do working tree principal é editado antes da aprovação** (seção 7). Até lá, ali só se lê. Isso inclui `git stash`, `checkout`, `switch`, `reset`, build e teste.
- Experimentos (mutação, teste temporário, build, teste) rodam **só** no worktree isolado da seção 5.1.
- **Zero escrita no GitHub sem confirmação explícita** do dev, item a item (seção 9).
- Não commite e não dê push. Commit e push ficam com o dev.

## 1. Chave da issue

1. Se veio argumento (`/resolver-review EN-1234`), use-o como chave. Ele tem prioridade sobre a branch.
2. Sem argumento, extraia a chave de `git rev-parse --abbrev-ref HEAD` no padrão `{tipo}/{ISSUE-KEY}` (ex.: `feature/EN-5386` → `EN-5386`).
3. Sem argumento e sem chave reconhecível na branch, pergunte a chave pelo `AskUserQuestion`.

## 2. PR

1. `git fetch origin --prune`. Repo: `gh repo view --json nameWithOwner -q .nameWithOwner` (vira `<owner>` e `<repo>` nas queries abaixo).
2. Encontre o PR aberto da issue:
   - Sem argumento: `gh pr view --json number,url,title,body,baseRefName,headRefName,headRefOid,author` na branch atual.
   - Com argumento: `gh pr list --state open --limit 100 --json number,headRefName,title` e escolha o PR cuja `headRefName` termina em `/<KEY>` (ou é igual a `<KEY>`). Depois rode o `gh pr view <número> --json ...` acima.
   - Nenhum PR, ou mais de um candidato: pergunte pelo `AskUserQuestion`. Sem PR aberto para a issue, pare e avise.
3. **Branch do PR vs. branch local**:
   - Branch atual ≠ `headRefName`: com o working tree limpo, pergunte se pode trocar para a branch do PR. Com mudanças não commitadas, **não troque**: analise lendo `origin/<headRefName>` (`git show origin/<headRefName>:<arquivo>`, worktree da 5.1 criado a partir de `origin/<headRefName>`) e, na seção 8, peça ao dev para trocar de branch antes de aplicar.
   - `HEAD` atrás de `headRefOid` (`git merge-base --is-ancestor HEAD <headRefOid>` com sucesso e SHAs diferentes): avise que os comentários podem citar código que o checkout local não tem e pergunte se quer dar `git pull` antes de seguir.
   - `HEAD` à frente do PR ou com mudanças não commitadas: analise o estado local (é sobre ele que o fix vai cair) e marque como **já resolvido** o comentário que o código local já corrige.

## 3. Contexto

Leia tudo antes de olhar o primeiro comentário. Comentário analisado sem contexto vira falso "correto".

1. **PR**: título, descrição e branch base. A descrição diz o que o autor quis fazer e as decisões já explicadas.
2. **Jira** pelo MCP Atlassian (`getJiraIssue`, cloudId `lacuna.atlassian.net`): título, tipo, descrição, critérios de aceite e **todos os comentários**. Os comentários costumam ter a regra de negócio real e exceções combinadas. Leia issues relacionadas ou o epic quando a issue citar dependência ou contrato de outro sistema. Se o MCP falhar ou a issue não existir, siga só com o PR e diga isso no resumo.
3. **Diff do PR**: `gh pr diff <número> --name-only` para o mapa de arquivos. Leia o diff completo só dos arquivos citados nos comentários.
4. **Regras do repo**: `CLAUDE.md` da raiz e das pastas citadas, `REVIEW.md` se existir, e a skill de convenções de review do projeto quando houver (ex.: `cnb-reference:cnb-review-conventions` em repo CNB/Lacuna). Comentário que pede o contrário de uma convenção deliberada do repo não procede.

## 4. Comentários pendentes

1. **Threads de review** (comentários em linha). Rode e guarde a saída inteira:

   ```bash
   gh api graphql --paginate -f owner=<owner> -f repo=<repo> -F number=<número> -f query='
   query($owner:String!,$repo:String!,$number:Int!,$endCursor:String){
     repository(owner:$owner,name:$repo){pullRequest(number:$number){
       reviewThreads(first:50,after:$endCursor){pageInfo{hasNextPage endCursor}
         nodes{id isResolved isOutdated path line originalLine startLine
           comments(first:50){nodes{author{login} body createdAt url diffHunk}}}}}}}' \
     --jq '.data.repository.pullRequest.reviewThreads.nodes[] | select(.isResolved | not)'
   ```

   Cada thread não resolvida é um item. Guarde o `id` da thread: a seção 9 usa. Leia a thread inteira, não só o primeiro comentário: as respostas podem ter estreitado o pedido, ou o autor do PR já ter respondido. Thread `isOutdated` entra também: localize o trecho atual pelo `diffHunk` (a linha pode ter mudado) e verifique se o problema continua.
2. **Comentários gerais**: `gh pr view <número> --json reviews,comments`. O corpo de cada review (`COMMENTED`/`CHANGES_REQUESTED`) e os comentários da conversa do PR não têm estado de resolvido. Entram como item quando pedem algo concreto e não têm resposta posterior do autor do PR tratando o ponto. Ignore aprovação sem texto, "LGTM", resumo/walkthrough automático de bot e aviso de CI. Comentário de bot com pedido concreto conta como qualquer outro.
3. Numere os itens por arquivo e linha; comentários gerais vão no fim.
4. Nenhum item pendente: diga isso em uma linha e pare.

## 5. Análise de cada comentário

Analise **cada item separadamente**, com o mesmo rigor, um de cada vez.

1. **O que o revisor afirma**: separe afirmação verificável (bug, teste que não testa, edge-case, performance, violação de convenção), pergunta e preferência de estilo.
2. **Leia o código real** em volta do trecho, e chamadores, contrato e testes quando o ponto depender deles. Não confie na descrição do revisor sobre o que o código faz.
3. **Verifique empiricamente** quando a afirmação for testável e o custo for razoável (seção 5.1):
   - "Esse teste não testa nada" / "não cobre X": quebre no código de produção exatamente a condição que o teste deveria pegar e rode só esse teste. Continuou green → o comentário procede. Ficou red na asserção esperada → não procede.
   - "Isso quebra com X" / edge-case: escreva um teste temporário com a entrada X, ou rode o cenário, e veja o resultado.
   - Performance (N+1, consulta em loop): conte as chamadas ou veja a query gerada quando der.
   - Afirmação que não dá para testar barato: argumente pelo código, com `arquivo:linha`, e diga "verificado só por leitura".
4. **Confronte com o Jira e a descrição do PR**: o "problema" pode ser comportamento pedido no card ou combinado nos comentários.
5. **Veredito**:
   - **Correto**: você consegue descrever o cenário concreto em que o problema aparece (entrada/estado → resultado errado) ou o experimento confirmou.
   - **Parcialmente correto**: o problema existe, mas o fix sugerido pelo revisor está errado ou é maior do que precisa.
   - **Incorreto**: o código já trata o caso (guard, validação antes no fluxo, tipo não-nulo, constraint), o experimento contradisse o comentário, ou ele contraria a issue ou uma convenção deliberada do repo.
   - **Já resolvido**: o código atual (local ou um commit posterior ao comentário) já corrige.
   - **Decisão sua**: pergunta ou preferência sem certo ou errado. Dê sua recomendação, com o porquê.

   Se você não consegue escrever o cenário de falha, o veredito não é "correto".
6. **Fix proposto**: mudança concreta ("trocar X por Y", com snippet curto quando ajudar), incluindo o teste a criar ou ajustar quando o fix muda comportamento. Para "incorreto" e "já resolvido", nenhum fix: anote o argumento, que vira a resposta ao revisor na seção 9.

Mais de 4 itens: dispare agentes `general-purpose` **numa única mensagem**, um por item (ou um por arquivo quando vários itens tocam o mesmo arquivo), em **somente leitura**: não editam arquivos, não rodam build ou teste e não rodam comando git que altere working tree, index ou branch. Cada agente recebe o resumo do contexto (seção 3), a thread inteira e as instruções dos passos 1-6, e retorna veredito, evidência com `arquivo:linha` e o experimento que decidiria o ponto. Modelo: `model: "sonnet"` para o caso geral e sem override quando o ponto envolver segurança, concorrência ou regra de domínio complexa. O main loop relê o código de cada item antes de aceitar o veredito do agente e roda os experimentos ele mesmo, em sequência.

### 5.1 Worktree isolado para experimentos

Crie só se algum item precisar de experimento. A cópia é um commit sintético com o estado atual, **incluindo** as mudanças não commitadas, montado com um índice temporário, sem tocar no working tree nem no index do dev. Rode numa **única** chamada `Bash`:

```bash
RR="$(mktemp -d)"
command -v cygpath > /dev/null && RR="$(cygpath -m "$RR")"
GIT_INDEX_FILE="$RR/idx" git read-tree HEAD &&
GIT_INDEX_FILE="$RR/idx" git add -A &&
T="$(GIT_INDEX_FILE="$RR/idx" git write-tree)" &&
C="$(git commit-tree "$T" -p HEAD -m resolver-review)" &&
git worktree add --detach "$RR/wt" "$C" &&
{ [ ! -f "$RR/wt/.gitmodules" ] || git -C "$RR/wt" submodule update --init --recursive; } &&
git -C "$RR/wt" status --porcelain && echo "RR=$RR"
```

Quando a análise for sobre `origin/<headRefName>` (seção 2, passo 3), crie direto com `git worktree add --detach "$RR/wt" origin/<headRefName>`.

1. Anote o `RR` impresso e use sempre o caminho literal `<RR>/wt`: variável de shell não persiste entre chamadas. `git status --porcelain` do worktree deve sair vazio; se não sair, ou algum comando falhar, siga só por leitura e diga isso no resumo.
2. Logo após criar, dispare restore e build da solução em background (`Bash` com `run_in_background: true`): o primeiro build é a etapa mais lenta e roda enquanto você analisa.
3. Edite só arquivos dentro de `<RR>/wt`, com `Edit` no trecho exato. Rode teste filtrado só pelo teste em questão, com `timeout 600` na frente quando o comando existir (mutação pode gerar loop infinito).
4. **Depois de cada experimento**, restaure: `git -C "<RR>/wt" checkout -- . && git -C "<RR>/wt" clean -fd`, e confirme que `git -C "<RR>/wt" status --porcelain` sai vazio antes do próximo.
5. Experimento sem resultado claro (build quebrou por motivo alheio, filtro não casou com nenhum teste): corrija uma vez. Falhou de novo, registre "não verificado empiricamente" e siga só por leitura.
6. No fim da análise: `git worktree remove --force "<RR>/wt"` e `rm -rf "<RR>"`.

## 6. Resumo

Mostre no chat:

```markdown
## Review do PR #<número> — <branch> (<N> comentários pendentes)

**Issue <KEY>**: <título> — <uma linha sobre o que o card pede>

1. `arquivo.cs:42` — @<revisor>: "<comentário, citado ou resumido>"
   - **Correto** — <por que, em uma linha>
   - Cenário: <o que verificou e o resultado; ex.: "tirei a condição `x > 0` que o teste deveria pegar e ele continuou green">
   - Fix proposto: <trocar X por Y>

2. `Service.cs:88` — @<revisor>: "<comentário>"
   - **Incorreto** — <por que>
   - Cenário: <ex.: "o controller já valida `[Required]` em `Dto.cs:12`; chamei com nulo e voltou 400 antes de chegar aqui">
   - Fix proposto: nenhum

3. Comentário geral — @<revisor>: "<comentário>"
   - **Decisão sua** — <as opções>
   - Recomendação: <qual e por quê>
   - Fix proposto: <se seguir a recomendação>
```

Cada item diz se o cenário foi verificado empiricamente ou só por leitura. Não invente problema para encher a lista nem amacie um "incorreto".

## 7. Aprovação

Termine com uma pergunta em texto no chat (não precisa ser `AskUserQuestion`):

- **Aplicar todos os corretos e parcialmente corretos** (recomendado, quando houver)
- **Aplicar só os itens** `<números>`
- **Nenhum**

Itens "decisão sua" só entram se o dev escolher explicitamente. **Não edite nenhum arquivo antes da resposta.**

## 8. Aplicação

1. Se a análise foi feita sobre `origin/<headRefName>` sem trocar de branch (seção 2, passo 3), peça ao dev para trocar para a branch do PR antes. Não troque com mudanças não commitadas.
2. Aplique só os itens aprovados, na ordem do resumo, no working tree principal. Fix que muda comportamento ganha teste novo ou ajustado no projeto de testes do repo.
3. Compile e rode os testes afetados. Refaça o experimento que provou o problema, agora sobre o fix (ex.: a mutação agora deixa o teste red; o teste do edge-case agora passa). Reporte o resultado real: passou, falhou (com a saída) ou não deu para rodar (dizendo por quê).
4. Se aplicar um fix revelar algo que contradiz a análise, pare e pergunte em vez de decidir sozinho.

## 9. Respostas no PR (oferecer)

Depois da aplicação (ou de "nenhum"), ofereça rascunhar uma resposta por item:

- **Aplicado**: o que mudou, em uma ou duas linhas.
- **Incorreto / já resolvido**: o argumento curto, com a evidência (`arquivo:linha` ou o experimento).
- **Decisão sua**: a decisão do dev.

Se o dev aceitar, mostre todos os rascunhos no chat. Recomende postar só depois que ele commitar e der push: "corrigido" sem o código no PR confunde o revisor.

Poste só com confirmação explícita, dizendo quais itens. Antes, mostre a conta ativa (`gh auth status`) para o dev confirmar que é ela que deve responder. Escreva cada resposta num arquivo do scratchpad e poste:

- Thread: `gh api graphql -f query='mutation($id:ID!,$body:String!){addPullRequestReviewThreadReply(input:{pullRequestReviewThreadId:$id,body:$body}){comment{url}}}' -f id=<threadId> -F body=@<arquivo>`
- Comentário geral: `gh pr comment <número> --body-file <arquivo>`

Marcar thread como resolvida é outra confirmação, pedida à parte: `gh api graphql -f query='mutation($id:ID!){resolveReviewThread(input:{threadId:$id}){thread{isResolved}}}' -f id=<threadId>`.
