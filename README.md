# Indie Battle Online — Downloads

Downloads oficiais do **Indie Battle Online** para Windows.

O Indie Battle é um jogo de tabuleiro digital em loop para **2 a 6 jogadores**. Cada uma das 30 casas do tabuleiro é um jogo indie. Os jogadores rolam o dado, conquistam jogos e recebem cartas com habilidades especiais, que evoluem até o nível 3. Também atacam uns aos outros, e vence quem ficar por último.

O **Indie Battle Online** permite jogar pela internet, com amigos em outras cidades. Também é possível jogar no mesmo computador.

**Versão disponível: 1.1.0-beta.1 (beta)**

## Download

| Arquivo | Tamanho | Para quê |
|---|---|---|
| [**⬇ Instalador — Windows x64**](https://github.com/GlobPerola/Indie-Battle-Downloads/releases/download/v1.1.0-beta.1/IndieBattleOnline-Setup-1.1.0-beta.1-x64.exe) | 107 MB | Instala o jogo, com atalho no menu Iniciar. **Recomendado.** |
| [**⬇ Versão portátil — Windows x64**](https://github.com/GlobPerola/Indie-Battle-Downloads/releases/download/v1.1.0-beta.1/IndieBattleOnline-1.1.0-beta.1-portable-x64.exe) | 99 MB | Roda sem instalar. |

Guia de conexão online: [CONEXAO_ONLINE.txt](https://github.com/GlobPerola/Indie-Battle-Downloads/releases/download/v1.1.0-beta.1/CONEXAO_ONLINE.txt) · Página da versão: [v1.1.0-beta.1](https://github.com/GlobPerola/Indie-Battle-Downloads/releases/tag/v1.1.0-beta.1)

Não é preciso ter conta no GitHub para baixar.

## SHA-256

| Arquivo | SHA-256 |
|---|---|
| `IndieBattleOnline-Setup-1.1.0-beta.1-x64.exe` | `62928b2887e12831e6be5c77ac49e09e99701c096a2358a769310dcc4df395a9` |
| `IndieBattleOnline-1.1.0-beta.1-portable-x64.exe` | `0942b21aa37eaf431713bab091f73cf72e3749c56aacbcbdebf8bb412b4df17d` |

Os mesmos valores estão em [`SHA256SUMS.txt`](SHA256SUMS.txt). Para conferir, abra o PowerShell na pasta do download:

```powershell
Get-FileHash .\IndieBattleOnline-Setup-1.1.0-beta.1-x64.exe -Algorithm SHA256
Get-FileHash .\IndieBattleOnline-1.1.0-beta.1-portable-x64.exe -Algorithm SHA256
```

O valor mostrado precisa ser igual ao da tabela (maiúsculas e minúsculas não importam). Se for diferente, não execute o arquivo.

## Requisitos

- Windows 10 ou 11, 64 bits (x64).
- Tela de 1280×720 ou maior.
- Cerca de 400 MB livres.
- **Partida no mesmo computador:** não precisa de internet.
- **Partida online:**
  - todos os jogadores precisam da **mesma versão** (1.1.0-beta.1);
  - o anfitrião precisa receber conexões (porta TCP 47823 encaminhada no roteador ou VPN como o Tailscale). Os detalhes estão em `CONEXAO_ONLINE.txt`.

## Instalação

1. Baixe `IndieBattleOnline-Setup-1.1.0-beta.1-x64.exe` e confira o SHA-256.
2. Execute o arquivo. O instalador **não pede administrador**: ele instala só para o usuário atual, em `%LOCALAPPDATA%\Programs\IndieBattleOnline`.
3. Escolha a pasta, se quiser, e diga se quer um atalho na área de trabalho. O atalho do menu Iniciar é sempre criado.
4. Abra o **Indie Battle Online (beta)** pelo menu Iniciar.
5. Na primeira vez que você criar uma sala online, o Firewall do Windows pergunta se o jogo pode receber conexões. Permita **só em redes privadas**.

Para desinstalar, use Configurações > Aplicativos > Indie Battle Online (beta) > Desinstalar. Os salvamentos são preservados.

## Versão portátil

1. Baixe `IndieBattleOnline-1.1.0-beta.1-portable-x64.exe` e confira o SHA-256.
2. Execute o arquivo. O jogo abre sem instalar nada. A primeira abertura pode levar alguns segundos.

A versão instalada e a portátil guardam os salvamentos na mesma pasta: `%APPDATA%\Indie Battle\saves`.

## Aviso do Windows (SmartScreen)

Os executáveis **não têm assinatura digital**, por isso o Windows SmartScreen pode mostrar "O Windows protegeu o computador". Confira o SHA-256 antes de executar. Depois clique em **Mais informações** e em **Executar assim mesmo**.

## Como jogar online

1. **Anfitrião:**
   1. Clique em **Multiplayer Online → Criar partida**.
   2. Escolha a forma de conexão e clique em **Criar sala**.
   3. Clique em **Copiar convite** e envie o convite por uma conversa privada. O convite é uma chave: não o publique.
2. **Convidados:**
   1. Clique em **Multiplayer Online → Entrar em partida**.
   2. Cole o convite e clique em **Conectar**.
   3. Clique em **Estou pronto**.
3. O anfitrião clica em **Iniciar partida**.

O computador do anfitrião executa as regras, rola o dado e salva a partida. Se ele fechar o jogo, a partida para para todos e pode ser retomada depois pelo salvamento dele.

**Qual conexão usar:**

| Situação | Conexão |
|---|---|
| Todos na mesma rede | Conexão direta com o IP local. |
| Internet, com acesso ao roteador | Conexão direta, encaminhando a porta TCP 47823. |
| Provedor com CGNAT ou sem acesso ao roteador | VPN com o Tailscale. |

O guia completo está em `CONEXAO_ONLINE.txt`.

Para jogar no mesmo computador, escolha **Partida Local** e a quantidade de jogadores.

## Versão beta

- Esta é uma **versão de teste** do multiplayer pela internet.
- **Testado:** partidas completas com 2 a 6 jogadores e o aplicativo instalado em um único computador.
- **Ainda não testado:** conexão entre computadores de redes ou cidades diferentes.
- Relate problemas com a mensagem exibida e a forma de conexão usada.

## Código-fonte

Este repositório contém apenas os downloads. O código-fonte do jogo é privado e não é publicado aqui. Os arquivos "Source code" que o GitHub mostra automaticamente em cada Release contêm só este repositório: o README e a lista de hashes.

---

Indie Battle © Glob. Os nomes dos jogos indie citados pertencem aos seus respectivos donos. As ilustrações do jogo são originais.
