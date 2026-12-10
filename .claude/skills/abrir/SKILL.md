---
name: abrir
description: Abre a sessão de trabalho neste repositório segundo a metodologia da estação (C:\Claude\docs\metodologia.md).
disable-model-invocation: true
model: sonnet
---

# Abrir a sessão

Siga na ordem e pare para perguntar se algo não bater. Todo comando git leva
`-C "<pasta completa do repositório>"` (`<repo>` abaixo): numa pasta que não é
repositório, o git responde pelo repositório da raiz da estação.

0. **Máquina** (ADR 0023 da estação; só no desktop ou no notebook, não na
   nuvem). Rode uma vez, antes de tudo:
   `powershell -ExecutionPolicy Bypass -File C:\Claude\ferramentas\sincronizar.ps1 -Puxar`.
   Traz o que houver no GitHub para todos os repositórios desta máquina,
   inclusive a estação (leva de 20 a 45 s). Só avança repositório limpo e em
   linha reta. Diga ao Ricardo só os alertas: repositório que ficou `atras`,
   `sujo`, `frente`, linha `PENDENCIA` e pendência de conformidade. Não
   resolva alerta de outro repositório aqui: ele se resolve na sessão dele.
1. **Git.** Busque antes de olhar, num comando só:
   `git -C <repo> fetch origin; git -C <repo> status -sb` (o status antes do
   fetch compara com a busca anterior). Diga o branch atual, se há
   arquivo alterado e se o branch principal está atrás do GitHub. Se estiver no
   principal, lembre que o trabalho vai num branch de tarefa (o push ao principal
   é bloqueado).
   **Pull automático.** Se o `status` não mostra nenhum arquivo alterado nem
   novo e o branch atual está só atrás do GitHub (`[behind N]`, sem `ahead`),
   rode `git -C <repo> pull --ff-only` e diga quantos commits vieram. Em
   qualquer outro caso (arquivo alterado, `ahead`, `ahead` e `behind` juntos,
   branch sem upstream), não puxe: só avise, e proponha o comando ao Ricardo.
   Trocar de branch nunca é automático.
   **PRs abertos.** `gh pr list -R <dono>/<repo> --json number,title,headRefName`:
   diga número, título e branch de cada um. Para conferir um deles nesta
   máquina, o comando é `git -C <repo> switch <branch>` (o fetch já trouxe o
   branch; não precisa de `fetch origin pull/N/head`). Só troque se o Ricardo
   pedir, e só com a árvore limpa.
2. **Guarda.** Se existir `.githooks/`, confirme `git -C <repo> config --get core.hooksPath`
   = `.githooks` (o hook de abertura já tenta ativar).
3. **Estado.** Leia do `ESTADO.md` o cabeçalho, onde o projeto está, o que vem
   a seguir e as pendências com o Ricardo. A lista de leitura dele é a única,
   mas só se segue depois do passo 5, e só nos itens que o objetivo pede.
   Se ele divergir do GitHub (cita issue já fechada, não cita issue aberta),
   vale o GitHub: diga ao Ricardo.
   **Kit.** O hook de abertura pode mostrar `(aviso) kit ... reaplicar quando o
   projeto for aberto`. Só `kit abaixo da versao minima` é pendência que vira
   issue.
   Nenhum dos dois abre sessão sozinho (ADR 0014 da estação). Se a sessão tem
   trabalho, a correção do `ESTADO.md` e a reaplicação do kit entram no PR
   dela. Se é só de conferência, ficam para a próxima sessão com trabalho.
4. **Resumo curto ao Ricardo**, só com: onde o projeto está, o próximo passo, o
   que está pendente com ele.
5. **Objetivo.** A sessão tem um objetivo só (ADR 0013 da estação); diga ao
   Ricardo qual é. Se não há trabalho (só conferência, nada a mudar), diga isso
   e pare: sem issue, sem branch.
   - **Cabe nesta sessão:** sem issue (ADR 0017 da estação). Vá direto ao branch.
   - **Atravessa mais de uma sessão:** precisa de issue. Se ainda não tem, mostre
     o título e uma frase, sem nenhum valor individual de dado no texto, e crie
     você mesmo: `gh issue create --title "..." --body-file <arquivo>` (o corpo
     vai num arquivo do scratchpad, escrito numa chamada anterior e citado pelo
     caminho literal, sem variável: texto no `--body` que cita um comando é
     julgado como comando pela guarda). O auto-add do Project a inclui; se não
     aparecer lá, `gh project item-add <N> --owner dutraricardo --url <url>`
     (Project 1 = institucional, 2 = pessoal).

   Branch sempre a partir do principal em dia: `git -C <repo> switch <principal>`,
   `git -C <repo> pull --prune`, `git -C <repo> switch -c <maquina>/<tema>-AAAAMMDD`.
   `<maquina>` é o conteúdo de `C:\Claude\.maquina` (`desktop` ou `notebook`).
   Na sessão de nuvem, o branch é o `claude/...` que a plataforma dá (ADR 0021
   da estação). O Ricardo não precisa ir à web.

   Com o objetivo definido, leia da lista de leitura do `ESTADO.md` só o que ele
   pede.

A sessão termina em um PR (`/encerrar`), que fecha a issue quando houver. Se o
Ricardo pedir outro objetivo no meio, proponha `/clear` e nova sessão (com issue,
se ele não couber numa sessão).

Nunca abra arquivo de dado real (`data/`, planilhas, bancos): o que o Claude lê
vai ao provedor. Para saber algo do dado, rode o script que imprime só agregado.
