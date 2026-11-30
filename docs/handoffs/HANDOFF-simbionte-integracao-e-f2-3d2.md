# HANDOFF SIMBIONTE integracao upstream e F2 3D2

## Proposito e estado

Este documento registra o historico do fork SIMBIONTE, a integracao upstream em
andamento e a sequencia segura para retomar o trabalho. E um handoff de processo:
os contratos de produto continuam no codigo, nas migrations e em `docs/specs/`.

Ultima atualizacao: 30 de novembro de 2026.

O trabalho esta em uma branch isolada, sem commit de merge e sem push da
integracao. `develop` permanece inalterada por esta tentativa.

| Item | Estado registrado |
| --- | --- |
| Base local antes da integracao | `develop` em `4f31884c97354d9f47e7716be5b10b9955c448a5` |
| Snapshot upstream consultado | `upstream/main` em `57fcf8d0e686178973ac8f2cc82599762a358f5b` |
| Branch de integracao local | `codex/integration-upstream-2026-11-29` |
| Operacao atual | `git merge --no-commit --no-ff upstream/main` ainda aberto |
| Publicacao da integracao | Nenhuma |
| Proxima feature planejada | F2.3D2, Apply controlado; ainda nao implementada |

## O que foi concluido no SIMBIONTE

O fork ja possui as seguintes fundacoes, promovidas antes desta tentativa de
integracao:

- Cockpit V0 somente leitura, com rota, navegacao, i18n e testes focados.
- F2.3A, contrato de Business Profiles e planner puro; a referencia generica de
  recurso foi nomeada `resourceRef`, sem supor UUID.
- F2.3B, persistencia e RLS para Business Profiles, com migration, baseline e
  validacao em PostgreSQL 15 e 17 no CI da epoca.
- F2.3C, preview somente leitura: TARGET do catalogo local, BASE da persistencia
  e LOCAL do CRM; o planner e a unica fonte da classificacao.
- F2.3D1, autoridade do manifesto oficial por perfil, versao e digest, sem HMAC,
  segredo, service role writer ou Apply.

As migrations SIMBIONTE relevantes ja publicadas sao:

| Migration | Responsabilidade |
| --- | --- |
| `20261003212120_0623_business_profile_persistence.sql` | Persistencia e RLS de Business Profiles |
| `20261010020447_0627_business_profile_manifest_authority.sql` | Autoridade de manifesto e digest oficial |

Elas sao historico publicado do fork e nao devem ser renumeradas, editadas ou
recriadas. Seus apendices equivalentes no `supabase/baseline.sql` tambem devem
ser preservados quando a integracao for concluida.

## Ambiente local e validacao

O Docker Desktop foi ativado localmente (`Docker Engine 29.2.1`) e o Node canonico
portatil usado nas validacoes locais foi `E:\Programas\hermes\node\node.exe`
(`v22.23.2`), com `pnpm` `9.15.9` e `NODE_OPTIONS="--max-old-space-size=8192"`
para `typecheck` e `test:unit`. `pnpm install --frozen-lockfile` concluiu sem
alterar `package.json` nem `pnpm-lock.yaml` fora do merge.

Resultados medidos na arvore integrada (ainda antes do merge commit e antes do
CI Linux canonico):

- `pnpm typecheck`: **PASS** (`exit 0`) apos regeneracao de `lib/database.types.ts`.
- `pnpm lint`, `pnpm lint:channels`, `pnpm lint:role-rank`: **PASS** (`exit 0`,
  0 erros no ESLint).
- `tests/unit/varredura-anon-e-o-ultimo-bloco.test.ts`: **PASS** (`5/5`).
- `tests/shell/colisao-de-migration.test.sh` (Git Bash, limpo e sob contexto CI
  sintetico `GITHUB_REF=refs/pull/7/merge ...`): **114/114 PASS** (`exit 0`).
- `tests/unit/colisao-fixtures-isolam-contexto-do-pr.test.ts`: expectativa
  atualizada para `114 casos`; no Windows/MSYS2 atingiu `ETIMEDOUT` aos 60s no
  caso 25/34 sem falhas ate aquele ponto (script subjacente provado `114/114`).
- `pnpm test:db` (**PG15** `pgvector/pgvector:pg15` e **PG17**
  `pgvector/pgvector:pg17`): `prelude` (3/3), `INSTALL` (`ON_ERROR_STOP=1`) e
  `UPDATE` (reaplicacao idempotente) **PASS** nos dois majors; `update.sh` do
  checkout **PASS** (`213` regras). **Invariantes NOT EXECUTED**, pois
  `scripts/conferir-isolamento-do-kit.sh` interrompeu antes do Vitest por
  resolucao de tag/release no fork sem `GH_TOKEN` (`v1.129.0` e `v1.63.0`
  ausentes em `origin`). O gate `test:db` nao esta declarado verde.
- `pnpm test:shell` (Git Bash no `PATH`): **BLOCKED (MSYS2/Windows)** — rodou
  dezenas de scripts ate erro de fork do MSYS2 (`child_copy: cygheap read copy
  failed`, Win32 error 5/6).
- `pnpm test:unit`: **FAIL no Windows** (`76 failed | 4196 passed | 2 skipped`
  arquivos), concentrado em incompatibilidades Windows/POSIX (`/bin/bash` via
  WSL ausente, `\` vs `/` em `path.relative`, `pdfjs-dist` com barra invertida,
  `SIGTERM`/`SIGKILL` e timeouts de 15s sob carga). Confirmacao final no CI
  Linux canonico.

## Integracao upstream em curso

O snapshot upstream foi consultado apenas para leitura. A distancia medida na
ocasião foi de 32 commits exclusivos do fork e 10.122 commits exclusivos do
upstream. Isso explica o tamanho da revisao: ela e uma reconciliacao controlada,
nao uma atualizacao rotineira.

Todos os seis arquivos antes marcados como `U` no indice foram reconciliados
(sem marcadores de conflito restantes e sem `U` em `git diff --name-only
--diff-filter=U`), mantendo o merge ainda aberto para revisao final:

| Arquivo | Situacao atual |
| --- | --- |
| `docs/architecture/README.md` | Reconciliado (upstream + `cockpit-simbionte.architecture.json`) e indexado |
| `lib/database.types.ts` | Regenerado exclusivamente a partir de Postgres efemero (`pgvector/pgvector:pg15`) com o `supabase/baseline.sql` integrado (`supabase@2.122.0` + `prettier`): 252 tabelas, 7 views e 357 funcoes; indexado |
| `scripts/conferir-isolamento-do-kit.sh` | Versao upstream mantida e indexada; `update.sh` do checkout validado em PG15/PG17, restando resolucao de tags no fork/CI |
| `supabase/baseline.sql` | Baseline upstream com os dois apendices SIMBIONTE (`0623` e `0627`) inseridos antes de `VARREDURA anon`, validado por `varredura-anon-e-o-ultimo-bloco.test.ts` e por `INSTALL`/`UPDATE` em PG15 e PG17; indexado |
| `tests/invariants/rls-completude-varredura.test.ts` | Tres provas proprias das tabelas Business Profile preservadas sobre a base upstream; indexado |
| `tests/shell/colisao-de-migration.test.sh` | Restaurados o isolamento `GITHUB_*` e o subcaso 28(c) de `HEAD` junto com o caso 34 (`0623→9593`, `0627→9594`), totalizando `114/114` casos verdes |

Alem dos seis arquivos acima, o gate de colisao foi formalizado em
`scripts/checar-colisao-de-migration.sh` (exclusao 1:1 pelos nomes exatos dos
pares `0623→9593` e `0627→9594`, mantendo falha para qualquer colisao nova) e a
expectativa de `tests/unit/colisao-fixtures-isolam-contexto-do-pr.test.ts` foi
atualizada de `111` para `114`.

## Decisao de colisao de migrations no fork

Foi encontrada uma colisao real: os numeros `0623` e `0627` ja pertencem a
migrations publicadas do SIMBIONTE, enquanto o upstream posterior reutilizou os
mesmos numeros para conteudo diferente. A regra escolhida para este fork e:

1. migrations SIMBIONTE publicadas permanecem imutaveis;
2. migrations importadas do upstream com NNNN em colisao recebem o proximo NNNN
   livre do namespace do fork;
3. timestamp e corpo SQL da migration upstream permanecem identicos;
4. o mapeamento e documentado e protegido pelo gate, sem excecao silenciosa;
5. a integracao continua sendo revista e testada como uma arvore unica.

Mapeamento iniciado contra o snapshot upstream acima:

| Nome upstream original | Nome no fork durante a integracao |
| --- | --- |
| `20261009175100_0623_pedido_sem_conector_nativo_vira_origem_generica.sql` | `20261009175100_9593_pedido_sem_conector_nativo_vira_origem_generica.sql` |
| `20261009235900_0627_cor_da_marca_no_tema_escuro.sql` | `20261009235900_9594_cor_da_marca_no_tema_escuro.sql` |

Os numeros `9593` e `9594` foram escolhidos a partir da populacao medida de
refs locais, `develop`, upstream e PRs abertos naquele momento. Antes de
publicar a integracao, a disponibilidade precisa ser medida novamente e o gate
de colisao precisa provar o mapeamento sem enfraquecer a deteccao de colisao
nova.

## Regras que permanecem em vigor

- Nao alterar `main`, nem fazer force push, rebase ou squash para resolver esta
  integracao.
- Nao editar migrations ja aplicadas ou publicadas.
- Nao declarar verde `test:db`, E2E ou CI antes de executar o gate correspondente.
- Nao iniciar a implementacao F2.3D2 enquanto a base integrada nao estiver
  revisada e verde.
- Nao usar service role como escritor do Apply; F2.3D2 deve permanecer sujeito
  a authz, RLS, releitura e replanejamento antes de qualquer mutacao.

## Proximos passos em ordem

1. Concluir a reconciliacao dos seis conflitos listados, sem copiar tipos gerados
   manualmente e sem posicionar os apendices SIMBIONTE depois da varredura final
   de `anon` no baseline.
2. Formalizar e testar o mapeamento de migrations importadas no gate de colisao,
   mantendo a deteccao de qualquer colisao futura.
3. Conferir a ausencia de marcadores de conflito, executar `git diff --check` e
   revisar o diff completo de integracao.
4. Executar os gates locais viaveis com Node 22 e pnpm 9.15.9: typecheck, lint,
   cercas de canal e role rank, unitarios, shell e invariantes em PostgreSQL 15
   e 17. Registrar separadamente qualquer limite ambiental.
5. Abrir revisao remota e aguardar os cinco gates canonicos: `verify`,
   `build-and-size`, `invariants`, `e2e` e `imagens-ok`.
6. Apenas apos revisao e CI verdes, criar o merge commit controlado e promover a
   integracao conforme uma missao explicita.
7. Retomar F2.3D2: aplicar o plano somente depois de reler, replanejar e
   verificar autoridade de manifesto; o `planHash` do preview nunca sera uma
   autorizacao de escrita.

## Comandos de retomada

Use estes comandos somente para inspecao durante a retomada:

```powershell
git status --short
git diff --name-only --diff-filter=U
git diff --check
git diff --cached --check
git rev-parse HEAD
git rev-parse upstream/main
```

Para validar o ambiente canonico local, execute pnpm pelo Node 22 portatil, nao
pelo Node global do Windows. Nenhum comando de validacao substitui a revisao do
diff de schema, do baseline e do mapeamento de migrations.
