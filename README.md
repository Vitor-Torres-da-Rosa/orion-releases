# orion-releases
Versões do ORION e do Servidor Orion para o botão Atualizar

Os apps procuram atualizações em
`https://github.com/Vitor-Torres-da-Rosa/orion-releases/releases/latest/download/atualizacao.json`.
Cada Release traz `Orion.apk`, `Servidor-Orion.apk` e `atualizacao.json` (versões, links, tamanhos e SHA-256).
Nada secreto vai aqui.

## Publicar uma versão nova

1. Os arquivos da versão são enviados para o ramo `pacote`.
2. Em **Actions → Publicar versão → Run workflow**, toque em **Run workflow**.
3. O workflow confere os arquivos, cria a Release (marcada como a mais recente) e apaga o ramo `pacote`.
