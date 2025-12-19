ATmega328P IR AC Controller – Reverse Engineering & Redesign

Este repositório documenta o trabalho de engenharia reversa, análise crítica e redesenho de hardware de uma placa baseada no ATmega328P, utilizada para automação de ar-condicionado via infravermelho (IR), com controle por sensor de movimento (PIR) e RTC (DS3231).

📌 Descrição do Projeto

A placa original tem a função de:

Detectar movimento através de um sensor PIR

Verificar se o evento ocorre dentro de um horário programado (RTC DS3231)

Enviar comandos IR para ligar/desligar um ar-condicionado

Receber feedback IR do equipamento para confirmar o estado (ligado/desligado)

O objetivo deste trabalho foi:

Realizar a engenharia reversa completa

Identificar inconsistências elétricas

Corrigir falhas de projeto

Redesenhar a placa visando confiabilidade, estabilidade e fabricação

🔍 O que foi encontrado na placa original

Durante a análise da placa original, foram identificadas diversas inconsistências técnicas, possivelmente causadas por erros de projeto ou limitações de roteamento:

Principais problemas encontrados:

RESET do ATmega sem pull-up, podendo causar resets aleatórios

LED IR transmissor com resistor de 10kΩ, impossibilitando a emissão adequada

Resistor de base do transistor (2N2222) de 150Ω, podendo sobrecarregar o pino do ATmega

LED de sinalização com resistor de 10kΩ, tornando-o praticamente invisível

Apenas um capacitor de desacoplamento, insuficiente para operação estável

Sensor IR ligado a pino sem interrupção, comprometendo a recepção confiável

Possível curto entre VCC e GND via jumper

AVCC ligado ao VCC através de resistor de 10kΩ, valor inadequado

Pino XTAL1 conectado ao TX, podendo causar comportamento imprevisível

✅ Melhorias aplicadas no novo projeto

A nova versão da placa foi totalmente revisada, mantendo a função original, porém corrigindo os problemas identificados.

📌 Mapeamento de pinos

D3 (INT1) → Receptor IR

D4 → Transmissor IR

D6 → Sensor PIR

D13 → LED de sinalização

🔧 Correções e melhorias técnicas
Sensor IR

Conectado ao D3 (INT1), permitindo uso de interrupção para recepção IR confiável

LED IR transmissor

Resistor limitador de 150Ω

Transistor 2N2222 com resistor de base de 1kΩ

Maior alcance IR sem risco ao ATmega

LED de sinalização

Resistor limitador de 150Ω, garantindo brilho adequado a 4,5V

Alimentação e estabilidade

Capacitores adicionados:

100nF (desacoplamento)

1µF e 10µF (filtragem e suavização)

AVCC ligado ao VCC via resistor de 100Ω, conforme boas práticas

Programação

Pads dedicados para FTDI:

VCC, GND, TX, RX, RST, DTR

Reset automático via capacitor de 100nF no DTR

🛠️ Conteúdo do repositório

✔ Esquemático (Schematic)

✔ Layout da placa (PCB – dupla face)

✔ Arquivos Gerber prontos para JLCPCB

✔ Documentação técnica

📦 Fabricação

Placa double layer

Componentes SMD e THT

Totalmente compatível com produção na China (JLCPCB)

📬 Observações

Este projeto não inclui firmware. O foco é exclusivamente o hardware, engenharia reversa e correção de projeto.
