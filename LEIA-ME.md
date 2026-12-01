# PULSO — como instalar e jogar

Guia rápido, do começo ao fim. Leia uma vez e nunca mais precisa.

---

## O que você precisa

1. **A sua cópia do jogo** (os arquivos do jogo no seu PC).
2. **O `PulsoLauncher.exe`** (o programa que você comprou).
3. Windows 10 ou 11.

O PULSO **não vem com o jogo**. Ele é a ferramenta que faz o **seu** jogo rodar
melhor. O jogo é a sua cópia, que você já tem.

---

## Requisitos e ressalvas (leia antes de comprar)

- **Processador com AVX2.** Esse é obrigatório: sem ele o jogo **nem abre**.
  Na prática, qualquer processador de **2015 pra cá** tem (Intel 4ª geração /
  Haswell em diante; AMD Ryzen). PC muito antigo não roda.
- **Placa de vídeo com DirectX 12.** Placas muito velhas não funcionam.
- **DLSS é ligado automaticamente só nas placas NVIDIA RTX 30, 40 e 50.** Nas
  **RTX 20** o DLSS dá tela preta (um conflito com o "DLSS Override" do app da
  NVIDIA), e em placas AMD, Intel ou GTX ele nem existe — nesses casos o PULSO
  **abre com DLSS desligado**, e a imagem aparece sempre. Quem tiver DLSS
  funcionando pode ligá-lo à mão no campo DLSS.
- **Geração de quadros da NVIDIA só nas RTX 40 e 50.** Nas outras placas, o
  PULSO usa a geração de quadros do **FSR 3**, que funciona em qualquer placa.
- **O jogo é pesado de processador (CPU).** Um processador fraco segura os FPS
  mesmo com uma placa de vídeo boa — e nesse caso **baixar gráficos não ajuda**.
  O PULSO mostra na tela (tecla **F2**) quando o limite é a sua CPU.
- **Memória.** O modo "Imagem bonita" (Series X) pede bastante memória do
  Windows. Em PC com pouca RAM, use os modos **Series S** e feche o navegador
  antes de jogar.
- **Primeira vez precisa de internet.** O PULSO baixa sozinho, uma única vez,
  os arquivos da NVIDIA e da AMD que ele usa.
- **Windows 10 ou 11**, 64 bits.
- **O resultado varia de PC para PC.** Quanto mais fraca a máquina, mais os
  ajustes ajudam — mas não existe milagre para hardware muito limitado.

---

## Passo 1 — Deixe os arquivos do jogo na pasta certa

O PULSO procura o jogo por um nome exato de arquivo. Dentro da pasta do seu
jogo tem que existir este arquivo, com este nome, sem mudar nada:

```
game_scarlett_master.exe
```

**Para que serve:** é o executável do jogo. O PULSO aponta para ele e o faz
rodar no Windows. Se o nome estiver diferente, ou o arquivo estiver em outra
pasta, o PULSO não encontra o jogo.

> Guarde o caminho dessa pasta — você vai indicá-la ao PULSO no Passo 3.

---

## Passo 2 — Confira que os arquivos são os certos (hash)

### O que é "hash" e para que serve

Hash é a **impressão digital** de um arquivo: um código único calculado a
partir de cada byte dele. Se **um único byte** mudar — porque o arquivo foi
alterado, corrompido no download, ou alguém mexeu nele — o hash muda **inteiro**.

Serve para você ter **certeza** de que:

- o seu `PulsoLauncher.exe` é **o nosso de verdade**, e não uma cópia que
  terceiros adulteraram ou infectaram;
- o seu `game_scarlett_master.exe` é a **versão compatível** e não foi
  modificado (versão trocada ou arquivo mexido pode fazer o PULSO não funcionar).

### As hashes oficiais (SHA-256)

| Arquivo | Hash SHA-256 |
|---|---|
| `PulsoLauncher.exe` | `585384cd3b5c56dc22066e3c6d65d3ea3af400380691bcd2a494e98da4a53018` |
| `game_scarlett_master.exe` | `e95020b2fa4a721db3df59fdecf75621730ac559d8835252f6c3b658d5a08993` |

Se o hash que você calcular **bater** com o da tabela, o arquivo está íntegro.
Se **não bater**, não use: baixe de novo (ou verifique a sua cópia do jogo).

### Como calcular o hash do seu arquivo

**Jeito 1 — pelo próprio Windows (recomendado, nada sai do seu PC):**

1. Abra o **Prompt de Comando** (tecla Windows, digite `cmd`, Enter).
2. Digite `certutil -hashfile ` (com um espaço no fim).
3. **Arraste o arquivo** para dentro da janela (ele cola o caminho sozinho).
4. Digite ` SHA256` no fim e dê Enter.

Exemplo:
```
certutil -hashfile "C:\...\PulsoLauncher.exe" SHA256
```
Compare o código que aparecer com o da tabela acima.

**Jeito 2 — por um site (sem enviar o arquivo para ninguém):**

- **https://emn178.github.io/online-tools/sha256_checksum.html**

Nesse site você escolhe o arquivo e ele calcula o hash **dentro do seu próprio
navegador** — o arquivo **não é enviado** para nenhum servidor. Por isso serve
até para o arquivo do jogo, com privacidade. Escolha o arquivo, veja o
resultado em "SHA256" e compare com a tabela.

---

## Passo 3 — Abra o PULSO e jogue

1. Dê dois cliques no **`PulsoLauncher.exe`**.
2. Clique em **"Procurar a pasta do jogo"** e escolha a pasta do Passo 1.
3. Escolha um **modo** (ou deixe no recomendado).
4. Clique em **JOGAR**.

Pronto. Não precisa instalar nada complicado, não pede administrador e não mexe
no seu Windows.

> Dentro do jogo: **F4** liga/desliga o FPS no canto, **F2** mostra/esconde a
> mensagem do que está limitando os quadros.

---

## Problemas comuns

### Tela preta: a imagem some, mas o menu e as legendas aparecem

É o **DLSS**. Em placas **RTX 20** (e em AMD/Intel/GTX) o DLSS dá tela preta —
a cena 3D fica preta, mas a interface continua funcionando.

O PULSO **já evita isso automaticamente**: ele só liga o DLSS nas RTX 30, 40 e
50. Se você estiver nessa situação, provavelmente alguém ligou o DLSS à mão.

**Como resolver:** no campo **DLSS**, escolha **Desligado**. A imagem volta na
hora. A cena menor continua funcionando (o próprio jogo reduz), então você não
perde desempenho.

Se você tem uma RTX 20 e **quer** usar o DLSS: abra o **app da NVIDIA** →
**Gráficos** → **Configurações do programa** → adicione
`%LOCALAPPDATA%\Pulso\PulsoCore.exe` → deixe **"DLSS Override"** em **Desligado**
(ou "Usar config do aplicativo"). Depois ligue o DLSS no PULSO.

---

## "Meu antivírus reclamou do PULSO" — por que, e por que está tudo bem

Pode acontecer de um antivírus acusar o `PulsoLauncher.exe`. Isso é **falso
positivo**. A explicação, simples:

O PULSO é um programa **novo** e ainda **sem assinatura digital paga**, que
**abre outro programa** (o motor que faz o jogo rodar). Alguns antivírus, por
precaução, desconfiam de **qualquer** programa novo que faça isso — mesmo sendo
100% honesto. É um palpite da máquina deles, não um vírus de verdade.

**A prova de que é falso alarme:**

- No VirusTotal, só **uns poucos** mecanismos automáticos de "palpite" acusam.
  Os grandes — **Microsoft Defender, Kaspersky, ESET, Bitdefender** — passam
  **limpo**.
- Você mesmo pode conferir, pelo **hash do Passo 2**, que o arquivo é
  **exatamente o nosso**, sem nada adicionado. Se o hash bate, não tem como ter
  vírus escondido: seria outro arquivo, com outro hash.
- O PULSO **não esconde nada**: ele não é compactado nem embaralhado. Qualquer
  um pode abrir e ver o que ele faz.

**Se o Windows mostrar "O Windows protegeu o seu PC" (editor desconhecido):**
clique em **"Mais informações"** e depois em **"Executar assim mesmo"**. Esse
aviso aparece para todo programa novo que ainda não é assinado — não quer dizer
que há algo errado.

**Se o seu antivírus apagar ou bloquear:** confira o hash (Passo 2). Batendo,
pode liberar com segurança na quarentena do seu antivírus.
