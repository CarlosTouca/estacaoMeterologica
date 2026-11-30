# Funcionamento geral da estação

## 1. Objetivo

A estação meteorológica de baixo custo foi concebida para registrar variáveis ambientais em localidades do interior de Pernambuco. A iniciativa busca gerar dados locais que possam apoiar estudos climáticos e atividades que dependem das condições do tempo.

## 2. Fluxo de aquisição

1. Os sensores realizam medições das grandezas para as quais foram projetados.
2. O ESP32 consulta os módulos conectados e organiza as leituras.
3. O firmware pode aplicar conversões, validações e identificação temporal.
4. Os dados podem ser enviados a um dashboard e, quando habilitado, registrados localmente.
5. As leituras ficam disponíveis para acompanhamento e análise.

O fluxo acima descreve a arquitetura pretendida. Frequência de amostragem, protocolo de comunicação, formato dos dados, tratamento de falhas e política de armazenamento precisam ser documentados a partir do firmware efetivamente utilizado.

## 3. Interfaces conhecidas

### Barramento I²C

A documentação do projeto indica GPIO 22 para SDA e GPIO 23 para SCL. BME680, SCD40, BH1750, DS1307 e INA219 são listados como módulos associados a esse barramento.

### Entradas e periféricos

- UVM-30A: a documentação indica uma saída em D1. Confirmar a numeração GPIO na placa e a faixa de tensão do sinal.
- MicroSD: aparecem os pinos D7, D2, D6 e D3. A correspondência de cada pino com os sinais SPI ainda precisa ser validada.

## 4. Pontos que precisam ser confirmados

- Modelo e revisão exatos da placa ESP32.
- Versões dos sensores e endereços I²C.
- Frequência de aquisição de cada variável.
- Protocolo e destino do dashboard.
- Formato e periodicidade de envio dos dados.
- Política de reconexão em caso de perda de comunicação.
- Formato dos arquivos gravados no MicroSD.
- Tratamento de leituras inválidas e sensores desconectados.
- Calibração e posicionamento dos sensores.
- Identificação e integração do anemômetro e do pluviômetro.

## 5. Contexto de implantação

O README original cita instalações/desenvolvimento em Jataúba, Serra Talhada e Caruaru, Pernambuco. Para cada unidade, recomenda-se manter um registro com identificador da estação, localidade em nível apropriado, versão do hardware, versão do firmware, data de instalação e histórico de manutenção. Evite publicar coordenadas ou informações que exponham locais privados.
