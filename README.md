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

1. [Visão Geral e Escopo Funcional](#visão-geral-e-escopo-funcional)
2. [Auditoria Técnica da Placa Original](#auditoria-técnica-da-placa-original)
3. [Arquitetura do Hardware Redesenhado](#arquitetura-do-hardware-redesenhado)
4. [Mapeamento de Pinos e Detalhamento Elétrico](#mapeamento-de-pinos-e-detalhamento-elétrico)
5. [Interface de Programação e Manufatura](#interface-de-programação-e-manufatura)
6. [Escopo do Repositório e Observações](#escopo-do-repositório-e-observações)
7. [Contato](#contato)

---

## Visão Geral e Escopo Funcional

O controlador foi concebido para automatizar o acionamento de equipamentos de climatização com verificação fechada de estado, operando na seguinte sequência funcional:

1. **Detecção de Ocupação:** monitora presença no ambiente através de um sensor **PIR**.
2. **Validação de Janela Horária:** verifica se o evento ocorreu dentro do período autorizado consultando o **RTC DS3231**.
3. **Acionamento por Infravermelho:** transmite comandos codificados via estágio emissor **IR** para ligar ou desligar o ar-condicionado.
4. **Confirmação de Estado:** lê o retorno de sinal infravermelho pelo receptor **IR** para confirmar se o equipamento efetivamente respondeu ao comando.

O objetivo da revisão foi preservar integralmente essa funcionalidade enquanto se eliminavam vulnerabilidades elétricas da versão original, elevando a estabilidade operacional, a margem de segurança dos componentes e a manufaturabilidade (DFM) da placa.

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
