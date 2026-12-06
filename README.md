# Indie Battle — Downloads

Downloads oficiais do **Indie Battle** para Windows.

O Indie Battle é um jogo de tabuleiro digital em loop para **2 a 6 jogadores no mesmo computador**. Cada uma das 30 casas do tabuleiro é um jogo indie. Os jogadores rolam o dado, conquistam jogos e recebem cartas com habilidades especiais, que evoluem até o nível 3. Também atacam uns aos outros, e vence quem ficar por último.

**Versão atual: 1.0.1**

## Download

| Arquivo | Para quê |
|---|---|
| [**Instalador (Windows x64)**](https://github.com/GlobPerola/Indie-Battle-Downloads/releases/latest/download/IndieBattle-Installer-x64.exe) | Instala o jogo, com atalho no menu Iniciar. |
| [**Versão portátil (Windows x64)**](https://github.com/GlobPerola/Indie-Battle-Downloads/releases/latest/download/IndieBattle-Portable-x64.exe) | Roda sem instalar. |

Todas as versões estão em [Releases](https://github.com/GlobPerola/Indie-Battle-Downloads/releases).

## Requisitos

- Windows 10 ou 11, 64 bits (x64).
- Tela de 1280×720 ou maior.
- Cerca de 400 MB livres.
- **Não precisa de internet.** O jogo funciona totalmente offline, sem conta, anúncios ou telemetria.

## Instalação

1. Baixe `IndieBattle-Installer-x64.exe`.
2. Execute o arquivo. O instalador **não pede administrador**: ele instala só para o usuário atual.
3. Escolha a pasta, se quiser, e diga se quer um atalho na área de trabalho. O atalho do menu Iniciar é sempre criado.
4. Abra o **Indie Battle** pelo menu Iniciar.

Para desinstalar, use Configurações > Aplicativos > Indie Battle > Desinstalar. Os salvamentos são preservados.

## Versão portátil

1. Baixe `IndieBattle-Portable-x64.exe`.
2. Execute o arquivo. O jogo abre sem instalar nada. A primeira abertura pode levar alguns segundos.

A versão instalada e a portátil guardam os salvamentos na mesma pasta: `%APPDATA%\Indie Battle\saves`.

## Aviso do Windows (SmartScreen)

Os executáveis **não têm assinatura digital**, por isso o Windows SmartScreen pode mostrar "O Windows protegeu o computador". Antes de executar, confira o SHA-256 (abaixo). Depois clique em **Mais informações** e em **Executar assim mesmo**.

## Conferir o SHA-256

Os hashes oficiais estão em [`SHA256SUMS.txt`](SHA256SUMS.txt) e na página de cada Release. No PowerShell, na pasta do download:

```powershell
Get-FileHash .\IndieBattle-Installer-x64.exe -Algorithm SHA256
Get-FileHash .\IndieBattle-Portable-x64.exe -Algorithm SHA256
```

O valor mostrado precisa ser igual ao do `SHA256SUMS.txt` (maiúsculas e minúsculas não importam). Se for diferente, não execute o arquivo.

Versão 1.0.1:

| Arquivo | SHA-256 |
|---|---|
| `IndieBattle-Installer-x64.exe` | `e6683b1b8c9a2f893acc0c34d3bd1f07e7b2f00878d0f046269ecbeae9e5dd7b` |
| `IndieBattle-Portable-x64.exe` | `45033b4063c8495fd76dd6edcfcb23e075e50f2a112839c3bea75dfa88a5c901` |

## Como jogar

Tudo é feito com cliques. No menu, escolha "Novo jogo" e a quantidade de jogadores. Na sua vez, clique em "Rolar dado" e em "Mover", use as cartas se quiser e clique em "Encerrar turno". Clique num painel, numa casa ou numa carta para ver os detalhes. F11 alterna a tela cheia.

## Código-fonte

Este repositório contém apenas os downloads. O código-fonte do jogo fica num repositório privado e não é público.

---

Indie Battle © Glob. Os nomes dos jogos indie citados pertencem aos seus respectivos donos. As ilustrações do jogo são originais.
