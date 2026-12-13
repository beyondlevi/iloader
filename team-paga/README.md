# iloader "Team Paga"

Fork do iloader (tag v2.4.5) que escolhe a team de desenvolvedor paga no login, em vez de cair na team gratuita da mesma Apple ID.

## O que muda

`src-tauri/src/account.rs`: o login passa a usar `TeamSelection::PromptOnce` com a team da variável `ILOADER_TEAM_ID` (padrão `93YH86Y6L3`). Se ela não existir na conta, usa a primeira team. As teams disponíveis e a escolhida aparecem no log.

A mudança está em `team-paga/iloader-team.patch`.

## Como compilar

```bash
git clone -b team-paga https://github.com/beyondlevi/iloader.git
cd iloader
git apply team-paga/iloader-team.patch
npm install
npm run tauri build
```

O build precisa embutir o frontend (`npm run tauri build`, não só o `cargo build`), senão o app abre com a tela branca.

## Status

Testado em 13/12/2026 no macOS: o app compilou e abriu normalmente. A instalação do SideStore pela team paga funcionou, mas o login dentro do SideStore ainda falhou e não foi investigado.
