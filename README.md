# ATmega328P IR AC Controller — Engenharia Reversa e Redesenho de Hardware

### Auditoria Elétrica, Correção de Falhas de Circuito e Redesenho de PCB Dupla Face para Automação de Climatização

![MCU](https://img.shields.io/badge/MCU-ATmega328P-1F3A5F?style=flat-square)
![Periféricos](https://img.shields.io/badge/Perif%C3%A9ricos-PIR%20%7C%20DS3231%20%7C%20IR-2B4C7E?style=flat-square)
![Engenharia](https://img.shields.io/badge/Escopo-Engenharia%20Reversa%20%26%20Redesenho-2B4C7E?style=flat-square)
![PCB](https://img.shields.io/badge/PCB-2%20Camadas%20SMD%2FTHT%20%7C%20JLCPCB-334E68?style=flat-square)
![Foco](https://img.shields.io/badge/Entrega-Hardware%20Only-1B6B52?style=flat-square)

---

Este repositório documenta o trabalho de **engenharia reversa, auditoria elétrica e redesenho completo de hardware** de uma placa controladora baseada no microcontrolador **ATmega328P**, voltada à automação de aparelhos de ar-condicionado via infravermelho (IR) com sensor de presença **PIR** e relógio de tempo real **RTC DS3231**.

A partir da análise crítica da placa original, foram diagnosticadas **9 falhas elétricas e de roteamento** — incluindo conflito entre clock e UART, risco de curto-circuito na alimentação, subdimensionamento de estágios ópticos e sobrecarga de GPIO — integralmente corrigidas em uma nova revisão de circuito e PCB pronta para manufatura em dupla face.

---

## Sumário

1. [Objetivo](#objetivo)
2. [Justificativa Técnica](#justificativa-técnica)
3. [Cenários de Uso](#cenários-de-uso)
4. [Auditoria Técnica da Placa Original](#auditoria-técnica-da-placa-original)
5. [Arquitetura do Hardware Redesenhado](#arquitetura-do-hardware-redesenhado)
6. [Mapeamento de Pinos e Detalhamento Elétrico](#mapeamento-de-pinos-e-detalhamento-elétrico)
7. [Interface de Programação e Manufatura](#interface-de-programação-e-manufatura)
8. [Escopo do Repositório e Observações](#escopo-do-repositório-e-observações)
9. [Contato](#contato)
10. [Stack Técnica e Tecnologias Utilizadas](#stack-técnica-e-tecnologias-utilizadas)

---

## Objetivo

O objetivo deste projeto é executar a **engenharia reversa, auditoria elétrica completa e redesenho de PCB** de uma placa controladora baseada em **ATmega328P** destinada à automação inteligente de aparelhos de ar-condicionado via infravermelho (IR).

A nova revisão preserva integralmente o propósito funcional do equipamento original — **detectar presença via sensor PIR**, **validar a janela horária no RTC DS3231**, **transmitir comandos IR** e **confirmar o estado do equipamento por retorno IR** — enquanto corrige todas as falhas de dimensionamento, roteamento e estabilidade encontradas na placa legada, entregando um projeto pronto para fabricação em dupla face.

---

## Justificativa Técnica

Placas eletrônicas desenvolvidas sem revisão formal de engenharia frequentemente chegam a campo com defeitos latentes difíceis de diagnosticar via software: travamentos intermitentes, alcance infravermelho insuficiente, aquecimento de pinos do microcontrolador e até riscos de curto-circuito durante a montagem.

O redesenho aqui documentado justifica-se pela eliminação sistemática dessas causas-raiz diretamente no hardware:

- **Confiabilidade Elétrica do Microcontrolador:** adição de filtragem multi-década (`100 nF` + `1 µF` + `10 µF`), correção do resistor de `AVCC` de `10 kΩ` para `100 Ω`, estabilização do pino `RESET` e remoção do conflito crítico entre `XTAL1` e `TX`.
- **Desempenho Real dos Estágios Ópticos e Proteção de GPIO:** redimensionamento do LED transmissor IR (`150 Ω`) com base do `2N2222` corrigida para `1 kΩ` (eliminando sobrecarga no pino do ATmega328P) e remapeamento do receptor IR para `D3 (INT1)`, permitindo decodificação determinística por interrupção externa.
- **Prontidão para Produção e Manutenção (DFM):** inclusão de pads dedicados para programação **FTDI** com auto-reset capacitivo (`100 nF` no `DTR`) e layout dupla face SMD/THT compatível com produção padrão na **JLCPCB**.

---

## Cenários de Uso

| Cenário de Aplicação | Como o Controlador Opera | Benefício Direto |
| :--- | :--- | :--- |
| **Eficiência Energética em Escritórios e Salas de Aula** | Aciona ou desliga o ar-condicionado automaticamente conforme presença detectada pelo PIR dentro dos horários comerciais programados no `DS3231`. | Redução expressiva do desperdício de energia com equipamentos ligados em ambientes vazios. |
| **Automação de Climatização em Hotelaria e Comércio** | Opera de forma autônoma sobre aparelhos split convencionais via infravermelho, confirmando o estado real do equipamento pelo receptor IR em `D3 (INT1)`. | Retrofit não invasivo de climatizadores existentes sem alterar a fiação elétrica de potência. |
| **Referência de Auditoria e Redesenho de Hardware (DFM)** | Documenta o processo prático de análise de falhas em placas legadas e aplicação de boas práticas AVR para produção em escala. | Material técnico de referência para revisão de esquemáticos e preparação de projetos para manufatura. |

---

## Auditoria Técnica da Placa Original

Durante a engenharia reversa da placa original, foram identificadas inconsistências críticas de esquemático, dimensionamento e roteamento. A tabela abaixo sintetiza cada problema diagnosticado, seu impacto técnico e a solução implementada no redesenho:

| # | Falha Encontrada na Placa Original | Impacto Técnico / Risco | Correção Aplicada no Redesenho |
| :---: | :--- | :--- | :--- |
| **1** | Pino `RESET` do ATmega328P sem resistor de pull-up | Resets espúrios e comportamento errático sob ruído elétrico | Circuito de reset estabilizado com pull-up adequado e auto-reset via capacitor `100 nF` no `DTR` |
| **2** | Possível curto-circuito entre `VCC` e `GND` via jumper | Risco de dano permanente à fonte e às trilhas de alimentação | Topologia de alimentação revisada e corrigida no esquemático e no layout |
| **3** | Pino `XTAL1` conectado à linha `TX` | Conflito direto entre oscilador e barramento UART, causando instabilidade severa | Separação completa das malhas de clock e comunicação serial, com pads FTDI dedicados |
| **4** | `AVCC` ligado ao `VCC` através de resistor de `10 kΩ` | Queda excessiva de tensão comprometendo estabilidade interna e seção analógica do MCU | Substituído por resistor de filtragem de **`100 Ω`**, seguindo boas práticas AVR |
| **5** | Apenas um capacitor de desacoplamento em toda a placa | Ripple elevado na alimentação e baixa imunidade a transientes de chaveamento | Adicionada rede capacitiva multi-década: **`100 nF` + `1 µF` + `10 µF`** |
| **6** | Receptor IR conectado a pino sem interrupção externa | Perda de pulsos e falha na decodificação confiável de quadros IR | Remapeado para **`D3 (INT1)`**, permitindo captura determinística por interrupção externa |
| **7** | LED transmissor IR com resistor limitador de `10 kΩ` | Corrente na faixa de microampères, impossibilitando alcance efetivo de emissão IR | Redimensionado para **`150 Ω`** acionado por estágio transistorizado |
| **8** | Resistor de base do transistor `2N2222` de `150 Ω` | Corrente excessiva drenada do pino GPIO do ATmega328P, com risco de sobrecarga | Corrigido para **`1 kΩ`**, garantindo saturação segura dentro dos limites do MCU |
| **9** | LED de sinalização com resistor de `10 kΩ` | Luminosidade praticamente imperceptível durante operação | Redimensionado para **`150 Ω`**, assegurando brilho adequado em alimentação de `4,5 V` |

---

## Arquitetura do Hardware Redesenhado

```mermaid
flowchart TB
    subgraph PWR["Alimentação e Integridade Elétrica (4,5 V)"]
        VCC["Barramento VCC + Filtragem (10 µF / 1 µF / 100 nF)"]
        AVCC["Filtro AVCC (Resistor 100 Ω)"]
        VCC --> AVCC
    end

    subgraph IN["Entradas e Referência Temporal"]
        PIR["Sensor de Presença PIR (D6)"]
        IR_RX["Receptor IR (D3 / INT1 — Interrupção)"]
        RTC["RTC DS3231 (Relógio de Tempo Real)"]
    end

    MCU["ATmega328P (Núcleo de Controle)"]

    subgraph OUT["Atuação IR e Sinalização"]
        IR_TX["D4 → 1 kΩ → Transistor 2N2222 → 150 Ω → LED Emissor IR"]
        LED["D13 → 150 Ω → LED de Sinalização"]
    end

    FTDI["Interface FTDI (VCC, GND, TX, RX, RST, DTR + 100 nF)"]

    VCC --> MCU
    AVCC --> MCU
    PIR --> MCU
    IR_RX --> MCU
    RTC <--> MCU
    MCU --> IR_TX
    MCU --> LED
    FTDI <--> MCU
```

---

## Mapeamento de Pinos e Detalhamento Elétrico

### Pinout Revisado (`ATmega328P`)

| Pino | Função | Circuito Associado | Benefício Técnico |
| :--- | :--- | :--- | :--- |
| **`D3 (INT1)`** | Receptor IR | Entrada dedicada de interrupção externa | Captura precisa de temporização dos protocolos IR sem bloqueio do loop |
| **`D4`** | Transmissor IR | `Rb = 1 kΩ` → `2N2222` → `R_LED = 150 Ω` → LED IR | Maior alcance de emissão infravermelha mantendo corrente segura no GPIO |
| **`D6`** | Sensor PIR | Entrada digital de detecção de presença | Leitura direta de eventos de ocupação do ambiente |
| **`D13`** | LED de Sinalização | Resistor limitador de `150 Ω` | Indicação visual clara de estado em alimentação nominal de `4,5 V` |
| **`AVCC`** | Alimentação Analógica | Acoplamento ao `VCC` via resistor de `100 Ω` | Filtragem adequada sem queda de tensão excessiva |
| **`FTDI`** | Programação / Debug | Pads `VCC`, `GND`, `TX`, `RX`, `RST`, `DTR` (`C = 100 nF`) | Gravação serial direta com reset automático sincronizado ao bootloader |

### Resumo das Melhorias de Circuito

- **Estágio Óptico (Emissão e Recepção IR):** a combinação do remapeamento do receptor para `D3 (INT1)` com o redimensionamento completo do estágio transmissor (`1 kΩ` na base do `2N2222` e `150 Ω` em série com o LED IR) elimina simultaneamente a sobrecarga no pino do microcontrolador e a falha de alcance da placa original.
- **Integridade de Alimentação:** a introdução da malha `100 nF` (desacoplamento local de alta frequência) somada a `1 µF` e `10 µF` (suavização e reserva de baixa frequência), aliada à correção do resistor de `AVCC` para `100 Ω`, assegura estabilidade sob pulsos de corrente do LED transmissor IR.

---

## Interface de Programação e Manufatura

### Interface FTDI

Foram incorporados pads dedicados para adaptador **USB-Serial FTDI** contendo todas as linhas necessárias para depuração e gravação in-circuit:
- **`VCC`**, **`GND`**, **`TX`**, **`RX`**, **`RST`** e **`DTR`** (com capacitor de acoplamento de **`100 nF`** ligado ao `RESET`, habilitando auto-reset durante o upload de firmware).

### Especificações de Fabricação (DFM)

| Atributo | Especificação |
| :--- | :--- |
| **Construção da PCB** | Dupla face (*2-layer*) |
| **Tecnologia de Montagem** | Mista (**SMD** + **THT**) |
| **Compatibilidade Fabril** | Padrão de manufatura pronta para fabricação em plantas como **JLCPCB** |

---

## Escopo do Repositório e Observações

> [!NOTE]
> **Escopo Exclusivo de Hardware:** este projeto não inclui firmware. O foco integral está na engenharia reversa da placa original, auditoria de falhas elétricas e documentação técnica do redesenho de circuito e PCB.

### Entregáveis Previstos no Projeto de Redesenho

- Documentação de auditoria elétrica e correções de engenharia reversa (`README.md`)
- Esquemático elétrico revisado (*Schematic*)
- Layout de PCB dupla face (*2-layer*)
- Arquivos Gerber compatíveis com fabricação na JLCPCB

---

## Contato

- **Autor:** Aislan Silva Costa — Engenharia de Hardware e Sistemas Embarcados
- **E-mail:** [comprasaislan@gmail.com](mailto:comprasaislan@gmail.com)
- **LinkedIn:** [linkedin.com/in/aislan-silva-costa-660814341](https://www.linkedin.com/in/aislan-silva-costa-660814341/)

---

## Stack Técnica e Tecnologias Utilizadas

| Categoria | Itens |
| :--- | :--- |
| **Hardware** | `ATmega328P` `RTC DS3231` `Sensor PIR` `Receptor IR` `LED Emissor IR` `Transistor 2N2222` `Interface FTDI (6 pinos)` `PCB Dupla Face (SMD/THT)` |
| **Protocolos** | `Infravermelho (IR)` `I2C (RTC)` `UART / FTDI (Auto-Reset DTR)` `Interrupção Externa (INT1)` |
| **Tecnologias** | `Engenharia Reversa` `Auditoria Elétrica` `PCB Design` `DFM (JLCPCB)` `Eletrônica Embarcada` `Automação de Climatização (HVAC)` |
