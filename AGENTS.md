# Regras do repositório da solução

- **Público, com a turma escrevendo.** Os alunos são colaboradores com escrita: empurram a
  própria branch e abrem PR contra a `main`, que só aceita PR com o CI verde e a aprovação de um
  code owner (a equipe, pelo `.github/CODEOWNERS`).
  As credenciais e as variáveis de produção ficam só no environment `producao`, que só a `main`
  alcança; nenhum workflow de PR usa secret.
- **Nenhum nome de cliente real.** A Já Chegou é fictícia.
- **Nada de segredo** no git. Credenciais ficam no `.env`, que o git ignora.
- **Prosa em português.**
- **O gate** é `make check` e passa antes de cada commit.
- **Testes da API** ficam em `api/test/`, não ao lado do código; a regra de testes colocados (`colocated-tests`) não se aplica a `api/`.

<!-- ahrena:agency:start -->
## Build work enters through the agency

Build work enters through a session that takes the role of the `athena` agent
(`ahrena-engineering-development:athena`, opened with `/issue-tl` on Claude Code):
the session reads her definition and is the tech lead of the issue until it ends.
She slices the story into plans, delegates each straight to its executor, opens
each plan's pull request, and has Argos review each pull request once, at its end,
after its checks have passed, in CI where CI runs Argos. Do not implement build
work directly. Where a session cannot take her role, call her as a subagent and
write what she returns for the person under `person-facing-text`, never pasting
her protocol block. Athena orchestrates; she does not write production code, pass
a review verdict, or apply a fix. Comments are decided by the checks
`ahrena-engineering-fundamentals` runs before each `git commit` and again in CI,
never by a review.

Explain work to nontechnical readers with accessible expert language, useful technical depth and evidence-bounded claims; follow [person-facing-text](ahrena-foundation:rules/person-facing-text.md).

When a failure a script could catch recurs, replace attention with an automated check and ship it merged; follow [automating-recurring-failures](ahrena-foundation:rules/automating-recurring-failures.md).
<!-- ahrena:agency:end -->
