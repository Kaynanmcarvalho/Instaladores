# Instaladores

Instaladores públicos da Muvta. O código fica nos repositórios privados; aqui só ficam os arquivos para baixar.

## Muvta Code (IDE para Windows)

- Baixar a versão atual: <https://github.com/Kaynanmcarvalho/Instaladores/releases/latest/download/muvta-code-windows-setup.exe>
- Cada versão é uma release `ide-v<versão>` com o instalador e o `.blockmap`.
- A release `ide` é o **canal de atualização**: guarda só o `latest.yml` que as IDEs instaladas leem. Não apague nem renomeie essa release, senão as IDEs param de achar atualização.

As releases são publicadas pelo script `config/scripts/publish-muvta-desktop-update.mjs` do repositório da IDE.
