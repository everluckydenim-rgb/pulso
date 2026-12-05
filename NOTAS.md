# PULSO — Notas de atualização

Histórico do que mudou em cada versão. A versão instalada aparece no alto do
PULSO. Quando sai uma nova, o próprio programa avisa e mostra o que mudou ao
clicar em **Atualizar**.

---

## 2.2.2
- **O update agora troca o motor de verdade.** Até aqui o PULSO comparava o
  motor que vinha no update com o que estava instalado **só pelo tamanho**. Dois
  motores com o mesmo tamanho e conteúdo diferente passavam batido — foi o que
  aconteceu aqui: 15.681.024 bytes nos dois, bytes diferentes, e o PULSO
  **manteve o motor antigo**. Quem atualizava continuava rodando o motor velho e
  as correções do update não valiam nada. Agora a conta é pelo **conteúdo**
  (SHA-256), com um carimbo ao lado que também confere tamanho e data, para um
  motor trocado por trás (antivírus, disco) ser pego também.
- **Se o motor antigo estiver aberto, o PULSO fecha, limpa e põe o novo** — sem
  perguntar. O caso comum não é um jogo aberto: é um motor que ficou pendurado
  de uma sessão anterior.

## 2.2.1
- **Correção importante do 2.2.** Quem usou o botão **Resetar config do jogo**
  perdia a geração de quadros sem nenhum aviso. O reset apagava o arquivo de
  ajustes do motor, e quatro ajustes que a geração de quadros precisa só
  existiam ali. Resultado: o jogo continuava **reservando a memória** da
  geração de quadros e **não recebia um único quadro gerado** — FPS pela
  metade, sem nada na tela explicando. Se o seu FPS caiu depois do 2.2,
  atualize.
- Agora o **próprio modo é dono desses quatro ajustes**, então nenhum reset
  leva eles embora.
- Um ajuste antigo de um modo que você depois desfez **não fica mais grudado**
  em todos os modos.

## 2.2
- **Freio de memória**: quando a placa já transbordou para a memória do PC e o
  PC está no fim da memória dele, o PULSO libera textura na hora certa, antes
  de o jogo fechar. Numa missão pesada do nosso PC de teste (RTX 3060 Ti de
  8 GB) o jogo fechava com erro de placa; agora ele apenas fica lento, e lento
  dá para jogar — fechado não.
- **Despejo de textura nas placas de 8 GB ou menos**: as texturas que estão em
  uso ficam na memória rápida da placa em vez de a placa jogar tudo misturado
  para a memória do PC. No cenário de trânsito pesado as travadas de cena
  cheia foram de 184 por sessão para **zero**, e o tempo da placa caiu de
  76 ms para 55 ms por quadro. Sem textura aparecendo atrasada.
- **Correção de travamento ao copiar textura**: certos formatos de textura
  comprimida derrubavam a cópia; agora a cópia passa por um caminho seguro.
- **NOVO JOGO e CONTINUAR**: a tela inicial mostra **CONTINUAR** quando já há
  progresso salvo, e um botão **NOVO JOGO** ao lado. O novo jogo guarda o save
  antigo numa cópia com data em vez de apagar.
- **Resetar config do jogo** (em *Meu PC está pronto?*): o jogo salva as
  configurações dele num arquivo próprio, e um arquivo sujo custava 70 a
  104 ms por quadro com picos de 166; depois do reset, 62 ms com pico de 72 —
  com a imagem num ajuste melhor. Os saves de progresso não são tocados.
- **Placas AMD e Intel**: o PULSO reconhece a placa e avisa com honestidade o
  que funciona e o que não funciona nela, em vez de prometer o que não entrega.
- **Etiqueta de impacto** em cada opção: IMAGEM, FLUIDEZ, VRAM, CPU ou
  SISTEMA, para ficar claro que mexer na nitidez não sobe o FPS.

## 2.1
- Mais estabilidade em PC apertado: quando falta memória ao preparar o quadro,
  o PULSO libera memória e tenta de novo em vez de fechar.
- O arquivo de log passou a ter limite de tamanho.

## 1.9
- **Visual novo** do PULSO.
- **Modos editáveis**: dá para ajustar cada modo e voltar ao padrão quando quiser.
- **Teclas**: tela para trocar as teclas do jogo.
- **Meu PC está pronto?**: confere o computador antes de jogar.
- **Máximo de FPS com a imagem original**: não diminui mais a resolução da
  cena e usa geração de quadros 2x.
- Cerca de 3 ms a menos por quadro no nosso PC de teste (RTX 3060 Ti).

## 1.8
- **Correção da tela preta em placas NVIDIA** (RTX 2060 e parecidas): um
  formato de imagem que a placa não consegue gravar derrubava a GPU e a cena
  ficava preta (o menu e as legendas continuavam). Agora o PULSO contorna esse
  formato em vez de perder a imagem — a cena aparece. Não muda nada em quem já
  estava funcionando.

## 1.7
- **Modo CAÇAR PROBLEMAS** agora faz um **teste de 5 minutos**: abre o jogo com
  o diagnóstico ligado, mostra uma contagem na tela e, no fim (ou se você fechar
  antes), prepara o relatório para o suporte automaticamente.

## 1.6
- **Trava de shader**: antes da primeira partida o PULSO obriga a compilar os
  shaders uma vez. Isso acaba com o travão no meio da ação da primeira vez.
  Depois de compilado, é só jogar quando quiser.
- **Enviar logs ao suporte** mais completo: cria um **número de chamado** na
  hora, calcula o **código de segurança (hash)** do anexo — que prova que o
  arquivo chegou íntegro, sem vírus — e tem um botão **Copiar tudo**.

## 1.5
- Aviso de nova versão **assim que o PULSO abre**.
- Modo **Máxima Qualidade** rodando em **Full HD**.
- A versão instalada passou a aparecer na tela.

## 1.4 e antes
- Ajuste automático pela placa de vídeo: DLSS ligado só nas NVIDIA RTX 30, 40 e
  50; nas demais (RTX 20, AMD, Intel, GTX) o PULSO abre com DLSS desligado para
  a imagem sempre aparecer.
- Geração de quadros da NVIDIA nas RTX 40/50; nas outras, geração de quadros do
  FSR 3 (funciona em qualquer placa).
- Modos prontos (Jogável agora, Imagem bonita, Máximo de FPS, De fábrica) e
  botão de atualização dentro do programa.

---

Suporte: **suporte@pcvitalis.com.br**
