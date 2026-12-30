# Agbau

Instrumento eletrônico de percussão do [Bongarbit](https://www.instagram.com/bongarbit/), feito com uma cabaça e 16 botões. Toca sem computador.

![O Agbau, de frente e de trás](docs/fotos/agbau-frente-e-verso.jpg)
*O Agbau de frente e o verso, com o tampo de compensado (fotos de Tarta de Melo, 09/11/2024)*

[![Assista ao vídeo](https://img.youtube.com/vi/48ikO1KuL8A/0.jpg)](https://youtu.be/48ikO1KuL8A)

*Ninho Brown, do Bongarbit, tocando o Agbau no Centro de Arte e Cultura Grupo Bongar - Guitinho da Xambá, em Olinda/PE*

## Como funciona

Os 8 botões de baixo ficam de um lado da cabaça e os 8 de percussão, do outro, como numa sanfona de oito baixos. Um Arduino
lê os botões e manda MIDI por USB para uma placa Bela, que toca os samples. Um voice coil colado no tampo faz o próprio
instrumento soar e vibrar.

```
16 botões (matriz 4×4) + repetição + loop
        │
Arduino Pro Micro ── MIDI e energia por USB ──► Bela ──┬──► P10 (mesa ou caixa)
                                                       └──► amplificador ──► voice coil no tampo
```

O Agbau é uma evolução técnica do [Agbaixo](https://github.com/bongarbit-org/agbaixo): o mesmo teclado e o mesmo firmware, com
a Bela no lugar do computador.

## Como tocar

- **Modo nota:** cada botão toca uma nota MIDI, no canal 9, enquanto está apertado. Os baixos são as notas 60 a 67, e a
  percussão, de 68 a 75. A intensidade é fixa (velocity 100).
- **Modo repetição:** dois toques no botão de repetição marcam o andamento. O botão de percussão apertado passa a se repetir, e
  o último botão de baixo escolhe a divisão do compasso: 2, 3, 4, 6, 8, 12, 16 ou 32. Segure o botão por mais de 1 segundo para voltar ao modo nota.
- **Looper:** o 1º toque grava, o 2º para de gravar e toca, o 3º grava por cima, o 4º para de gravar por cima. Segurar por mais
  de 1 segundo apaga. São até três camadas, de 64 mensagens cada.

Aproximar e afastar o tampo da barriga abafa e solta a vibração, um gesto que vem do berimbau. Esse efeito só existe no som do
próprio instrumento, não na saída P10.

### Comportamentos conhecidos

- **O bug que virou som.** Se o botão de repetição for apertado uma vez só, mais de um minuto depois do toque anterior, o
  andamento calculado dá zero, e a nota é reenviada muitas vezes por segundo. A repetição vira altura, com um timbre próprio em cada
  botão. Mantivemos esse erro de propósito.
- **Gravação por cima.** A contagem de botões apertados pode ficar inconsistente entre as camadas, e uma nota pode ser cortada
  logo depois de começar.

## Materiais

| Item | Quantidade | Observação |
|---|---|---|
| Cabaça cortada ao meio | 1 | 30 cm de altura, 22,3 cm de largura e 12,5 cm de profundidade |
| Tampo de compensado | 1 | preso por suportes de madeira colados na cabaça |
| Botão de arcade de 24 mm, padrão Sanwa | 8 | percussão |
| Botão de arcade de 16 mm | 8 | baixos |
| Botão com LED | 2 | repetição e loop |
| Arduino Pro Micro (ATmega32U4, 5 V, 16 MHz) | 1 | |
| Placa de ilha, diodos (16) e resistores de 220 Ω (4) | 1 | ver o layout abaixo |
| Placa Bela | 1 | |
| Módulo amplificador Adafruit MAX9744 e potenciômetro de volume | 1 | |
| Voice coil | 1 | colado no tampo |
| Conector P10 mono | 1 | |
| Power bank com rabicho USB-C | 2 | um para a Bela, outro para o amplificador |
| Alça | 1 | ideia de Ninho Brown |

## Eletrônica

A placa oficial é a **placa de ilha**, soldada à mão. O layout abre no [DIY Layout Creator](https://github.com/bancika/diy-layout-creator):
[arquivo .diy](Circuito/placa-de-ilha/agbau_v0_2.diy) · [PDF](Circuito/placa-de-ilha/agbau_v0_2.pdf)

![Layout da placa de ilha](Circuito/placa-de-ilha/agbau_v0_2.png)

![Placa de ilha do Agbau, frente e verso](docs/fotos/placa-de-ilha-frente-e-verso.jpg)
*A placa de ilha soldada à mão: (a) a frente, com o Arduino Pro Micro e os conectores dos botões; (b) o verso, com as trilhas feitas de fio de cobre (fotos de João Tragtenberg, 26/03/2024)*

| Pino do Pro Micro | Ligação |
|---|---|
| D6 a D9 | linhas da matriz 4×4 |
| D2 a D5 | colunas da matriz 4×4 |
| D15 | botão de repetição, para o GND (pull-up interno) |
| A1 | LED da repetição, com resistor de 220 Ω |
| A2 | LED do loop, com resistor de 220 Ω |
| A3 | botão ou pedal do loop, para o GND (pull-up interno) |

![Circuito de controle](docs/desenhos/circuito-de-controle.png)

A Bela e o amplificador precisam de **power banks separados**. Com um só, o laço de terra (ground loop) dá muito ruído. O
potenciômetro de volume age no amplificador, e não na saída P10. A saída MIDI DIN está na placa, mas nunca foi implementada.

![Circuito de áudio](docs/desenhos/circuito-de-audio.png)

## Estrutura

![O Agbau aberto](docs/fotos/agbau-aberto.jpg)
*O Agbau aberto: o voice coil, os suportes de madeira e a placa sobre a Bela (30/08/2024)*

A cabaça é cortada ao meio, com a borda nivelada na lixa, e furada para os botões. O tampo é parafusado nos suportes de madeira.
O passo a passo da construção ainda está por escrever.

## Experimento guardado aqui

A pasta [`Arduino/PaperPad`](Arduino/PaperPad) tem o código e os dados de um teste com um botão de papel condutivo, sensível à força do toque.
Ele não está nos instrumentos, que usam botões de arcade.

## Propostas de fabricação digital

O ramo [`propostas-de-fabricação-digital`](../../tree/propostas-de-fabrica%C3%A7%C3%A3o-digital) guarda a placa em KiCad e as peças
para impressão 3D, propostas por Giordano Gatti. Nenhuma das duas foi usada nos instrumentos: as placas são de ilha, feitas à mão,
e os suportes são de madeira.

## Engine de Áudio Bela (`Bela/agbau-sampler-poly/`)

Roda no **Bela** (computador embarcado baseado em ARM + BeagleBone Black) com latência de áudio ultra-baixa (~1ms).

### Mapeamento de samples

| Tipo | MIDI | Arquivos de sample |
|---|---|---|
| Baixo 1–8 | 60–67 | `b1.wav` – `b8.wav` |
| Percussão 1–8 | 68–75 | `p1.*` – `p8.*` |

Algumas percussões possuem múltiplos samples que são selecionados aleatoriamente a cada toque, adicionando variação expressiva.

### Classe `Sampler`
Cada um dos 16 samplers é independente e suporta:
- **Múltiplos arquivos WAV** por nota (seleção aleatória entre takes)
- **Envelope ADSR** com parâmetros configuráveis (attack, decay, sustain, release)
- **Modo Loop**: o sample é repetido enquanto a nota estiver ativa (usado nos ganzás — percussões 3 e 7)
- **Release on Note Off**: configura se o release do ADSR é disparado ao soltar a tecla

### Configuração de cada instrumento

```
Baixos (1–8):     ADSR(0.01s, 0.0s, 1.0, 1.0s) — ataque rápido, sustain total
Percussões (1–8): ADSR(0.01s, 3.0s, 0.0, 3.0s) — ataque rápido, decay longo
Ganzás (3 e 7):   ADSR(0.01s, 0.0s, 1.0, 0.1s) — modo loop ativado
```

## Como gravar o firmware no Arduino

1. Instale o **Arduino IDE 1.8.x** (versão legado): <https://www.arduino.cc/en/software>.
2. Copie as pastas de `Arduino/libraries/` para a pasta `libraries` do Arduino.
3. Em `File > Preferences`, no campo *Additional Board Manager URLs*, ponha:
   `https://raw.githubusercontent.com/sparkfun/Arduino_Boards/main/IDE_Board_Manager/package_sparkfun_index.json`
4. Em `Tools > Board > Boards Manager`, instale **SparkFun AVR Boards**.
5. Escolha a placa **Arduino Pro Micro** e o processador **ATmega32U4 (5V, 16MHz)**.
6. Conecte o Arduino pela USB, escolha a porta em `Tools > Port` e abra `Arduino/agbau/agbau.ino`.
7. Clique em **Upload**.

## Como instalar o projeto no Bela

Acesse a interface web do Bela pelo navegador em **`http://bela.local`** (ou `192.168.6.2` / `192.168.7.2` caso o endereço anterior não funcione).

### Opção 1 — Pela IDE web (upload arquivo por arquivo)

1. Na aba **Project Explorer**, clique em **New Project**, selecione **C++** e dê um nome ao projeto
2. Faça upload de cada arquivo de `Bela/agbau-sampler-poly/` usando o botão **Upload file**
3. Crie uma pasta `samples/` no projeto e faça upload dos arquivos `.wav` de `Bela/agbau-sampler-poly/samples/`

### Opção 2 — Via SSH/SCP (recomendado para projetos com muitos arquivos)

```bash
# Copie os arquivos C++ para o projeto no Bela
scp Bela/agbau-sampler-poly/*.{cpp,h} root@bela.local:~/Bela/projects/agbau/

# Copie os samples
scp Bela/agbau-sampler-poly/samples/*.wav root@bela.local:~/Bela/projects/agbau/samples/
```

### Finalizando

Verifique se a porta MIDI está correta em `render.cpp` (use `aconnect -l` no terminal SSH do Bela para confirmar):
```cpp
const char* gMidiPort0 = "hw:1,0,0";
```

Conecte o Arduino ao Bela via USB e clique em **Run** na interface web.

## Quem fez

| O quê | Quem |
|---|---|
| Ideia, forma e nome | Ninho Brown Xambá, a partir de um desenho em dupla com Jota |
| Alça | ideia de Ninho Brown Xambá |
| Percussão (samples) | Miguel Mendes |
| Baixos de berimbau | gravados em estúdio, em resposta a uma crítica de Thúlio Xambá ao som anterior |
| Eletrônica e programação | João Tragtenberg |
| Looper e duas réplicas, no IDMIL (Universidade McGill, 2024) | Giordano Gatti, com João Tragtenberg |

![Beto Xambá toca o Agbau](docs/fotos/beto-xamba-toca-o-agbau.jpg)
*Beto Xambá toca o Agbau na sambada de aniversário de Guitinho ([vídeo](https://youtu.be/DBf18HHdiLM), 26/04/2025)*

![Memé testa a alça](docs/fotos/meme-testa-a-alca.jpg)
*Memé testa a alça do Agbau (03/02/2025)*

## Licença

Licença própria do Bongarbit, em [LICENSE](LICENSE). O instrumento nasceu dos conhecimentos do Quilombo Urbano da Xambá.
Quer usar ou se inspirar nele? Fale com a gente. Se ele te trouxer ganho financeiro, contribua com uma parte para o
Centro de Arte e Cultura Grupo Bongar - Guitinho da Xambá, em Olinda/PE.
