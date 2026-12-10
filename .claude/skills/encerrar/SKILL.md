---
name: encerrar
description: Encerra a sessão de trabalho neste repositório segundo a metodologia da estação (C:\Claude\docs\metodologia.md).
disable-model-invocation: true
---

# Encerrar a sessão

Siga na ordem. Nada vai para o branch principal direto: só por PR, com merge
aprovado pelo Ricardo. Todo comando git leva `-C "<pasta completa do
repositório>"` (`<repo>` abaixo): numa pasta que não é repositório, o git
responde pelo repositório da raiz da estação.

A sessão termina em **um PR** que leva o `ESTADO.md` (se o estado mudou) e
fecha a issue do objetivo, quando houver: issue só existe para trabalho que
atravessa sessões (ADR 0017 da estação). Correções do review entram nesse
mesmo PR (ADR 0013 da estação).
Quando não há PR (ADR 0014 da estação):

- **Nada mudou e nada se decidiu** (só conferência): não há o que fazer. Sem
  PR, sem comentário, sem `ESTADO.md`. Diga ao Ricardo em uma linha.
- **Diagnóstico ou decisão sem mudança de arquivo**: havendo issue, comente
  nela o resultado e o próximo passo (`gh issue comment <N> --body-file <arquivo>`,
  sem valor individual de dado); sem issue, resuma ao Ricardo e, se a decisão
  muda alguma coisa, registre-a no `ESTADO.md` ou numa ADR no próximo PR.

1. **Verificação.** Se o repositório tem código: `uvx ruff check .` (o mesmo do CI) e, havendo
   `tests/`, `uv run pytest -q`. **Mostre a saída** ao Ricardo; "passou" sem a
   saída não conta. Falhou: corrija ou diga o que falta, sem comitar por cima.
2. **`ESTADO.md`**, se o que ele diz mudou: onde o projeto está, o próximo
   passo, perguntas em aberto para o Ricardo e a lista de leitura. Só o estado
   **deste** repositório: o de outro se aponta pela issue de lá. Estado se
   aponta, não se repete; relatório novo vai para `reports/<tema>_AAAAMMDD.md`.
   - **"Atualizado em" é um parágrafo só, o desta sessão, e substitui o
     anterior.** Nada de "Antes, ...": o histórico está no git e nos `reports/`.
   - **Teto de cerca de 120 linhas.** Passou, o trecho antigo vai para
     `reports/estado_AAAAMMDD.md` e o `ESTADO.md` aponta para ele.
   - **O que só acontece depois do merge** (reiniciar um serviço, rodar um
     comando) entra já agora, como "depois do merge: ...". Não abra outro PR
     só para registrar que foi feito: o `/abrir` seguinte confere.
3. **Commit** no branch da tarefa, mensagem em português, com as linhas de
   atribuição da sessão. Nunca `--no-verify`, nunca `git add -f`.
4. **Push** do branch (`git -C <repo> push -u origin <branch>`), em segundo
   plano (pode passar de 2 minutos); confira com
   `git -C <repo> ls-remote origin <branch>`.
5. **PR** para o principal com `gh pr create --body-file <arquivo>`, citando a
   issue se houver (`Closes #N` quando fechar: o GitHub só reconhece a
   palavra-chave em inglês). Texto sem valor individual de dado.
   **Escreva o corpo num arquivo do scratchpad numa chamada, e rode o `gh` em
   outra, com o caminho literal.** A guarda lê o arquivo antes de a chamada
   rodar: ela recusa o arquivo criado no mesmo comando e o caminho dentro de
   variável de shell. Vale também para `gh issue create` e
   `gh issue comment`.
6. **CI e revisão.** `gh pr checks <N> --watch` em segundo plano até terminar; vermelho: corrija
   no branch e repita. Verde: `/code-review` no diff e mostre os achados, só se
   o projeto é do tipo `prototipo_app` no `repos.json` da estação (ADR 0017); nos
   demais, o CI verde basta.
   - Arquivos copiados pelo `kit aplicar` (`.claude/hooks/`, `.claude/skills/`
     do kit, `.claude/settings.json`, `.claude/kit-versao`, `ci.yml`) ficam
     **fora** do review: foram revisados no PR da estação que os mudou.
   - Achado num arquivo do kit não se corrige aqui (o próximo `kit aplicar`
     desfaz). Se deixa sair dado ou apaga/publica no GitHub: issue na estação.
     Push ao principal o GitHub já recusa (ruleset, ADR 0016 da estação): não
     vira issue. Qualquer outro: um comentário na issue de casos
     de borda da estação (`gh issue comment 60 -R dutraricardo/claude-estacao`),
     sem sessão própria.
7. **Resumo curto**, só com: o que mudou, o link do PR, CI e revisão.
   Pergunte se pode fazer o merge.
8. **Merge, só com o "sim" do Ricardo:** `gh pr merge <N> --merge --delete-branch`.
   A guarda abre a janela de aprovação; quem aprova é ele (ADR 0012 da
   estação). Nunca `--admin`. Depois: `gh pr view <N> --json state` deve dizer
   `MERGED`; então `git -C <repo> switch <principal>` e `git -C <repo> pull --prune`,
   e confira que `git -C <repo> log -1` é o merge.
9. **Conferência final** (ADR 0023 da estação; só na máquina, não na nuvem):
   `powershell -ExecutionPolicy Bypass -File C:\Claude\ferramentas\sincronizar.ps1 -Somente <nome do repositório>`.
   Deve mostrar `frente=0`, `sujo=0` e nenhuma `PENDENCIA`. Se o merge ainda
   não veio, diga ao Ricardo que o trabalho está no GitHub, no branch do PR
   (número e link), e só entra no principal com o "sim" dele.
