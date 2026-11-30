# 🌦️ Estação Meteorológica de Baixo Custo

**Projeto desenvolvido pelo Grupo de Pesquisa em Automação e Sistemas (GPADS)**

---

## 📑 Sumário

- [Introdução](#-introdução)
- [Funcionamento do Sistema](#-funcionamento-do-sistema)
- [Componentes e Materiais](#-componentes-e-materiais)
- [Pinagem e Conexões](#-pinagem-e-conexões)
- [Descrição dos Componentes](#-descrição-dos-componentes)
  - [Banco de Baterias](#1-banco-de-baterias)
  - [Sensor SCD40](#2-sensor-scd40)
  - [Sensor de UV](#3-sensor-de-uv)
  - [Sensor de Luminosidade](#4-sensor-de-luminosidade)
  - [Módulo RTC](#5-módulo-rtc)
  - [Sensor BME680](#6-sensor-bme680)
  - [Conversor Step-Up](#7-conversor-step-up-dcdc)
  - [Anemômetro](#8-anemômetro)
  - [Pluviômetro](#9-pluviômetro)
- [Esquemático Eletrônico](#-esquemático-eletrônico)
- [Estrutura Mecânica](#-estrutura-mecânica)
  - [Tripé de Sustentação](#-tripé-de-sustentação)
  - [Estrutura da Estação](#-estrutura-da-estação)
- [Tratamento de Dados](#-tratamento-de-dados)

---

## 🌎 Introdução

As estações meteorológicas de baixo custo representam uma alternativa acessível e eficiente para o monitoramento das condições climáticas. Por meio de sensores eletrônicos, esses equipamentos permitem coletar informações importantes, como temperatura, umidade do ar, pressão atmosférica e outras variáveis meteorológicas.

Esses dados contribuem para compreender melhor as características climáticas do Agreste e do Sertão pernambucano, além de possibilitar o acompanhamento de possíveis mudanças nas condições do tempo.

Nesse contexto, está sendo realizado o desenvolvimento e a instalação de estações meteorológicas de baixo custo em cidades do interior de Pernambuco, como **Jataúba, Serra Talhada e Caruaru**. A iniciativa busca ampliar o acesso a informações meteorológicas locais, permitindo a coleta de dados diretamente nessas localidades.

Além de contribuir para pesquisas e estudos climáticos, o projeto pode auxiliar a população, os agricultores e outros setores que dependem das condições meteorológicas em suas atividades.

## ⚙️ Funcionamento do Sistema

A estação meteorológica utiliza um microcontrolador **ESP32**, responsável por processar os dados coletados pelos sensores e enviá-los para um dashboard, onde as informações podem ser visualizadas e acompanhadas.

O sistema monitora oito variáveis ambientais:

| Variável monitorada | Finalidade                                          |
| ------------------- | --------------------------------------------------- |
| Temperatura         | Monitoramento da temperatura ambiente               |
| Umidade             | Medição da umidade relativa do ar                   |
| CO₂                 | Monitoramento da concentração de dióxido de carbono |
| Luminosidade        | Medição da intensidade luminosa                     |
| Índice UV           | Monitoramento da radiação ultravioleta              |
| Pressão atmosférica | Medição da pressão do ar                            |
| Velocidade do vento | Monitoramento por meio do anemômetro                |
| Precipitação        | Medição do volume de chuva pelo pluviômetro         |

### 🔋 Sistema de Alimentação

A alimentação energética é realizada por um banco composto por **três baterias 18650**, cada uma com capacidade de 2.200 mAh e tensão nominal de 3,7 V. O conjunto é recarregado por meio de um painel solar.

Um conversor elevador de tensão (*Step-Up DC/DC*) é utilizado para elevar a tensão de alimentação do banco de baterias para 5 V, fornecendo energia ao ESP32.

---

## 🧩 Componentes e Materiais

| Componente              | Modelo / Especificação            | Função                                     |
| ----------------------- | --------------------------------- | ------------------------------------------ |
| Microcontrolador        | ESP32                             | Processamento e transmissão dos dados      |
| Sensor ambiental        | BME680                            | Temperatura, umidade, pressão e gases      |
| Sensor de CO₂           | SCD40                             | Medição da concentração de CO₂             |
| Sensor de luminosidade  | BH1750                            | Medição da intensidade luminosa            |
| Sensor UV               | UVM-30A                           | Medição da radiação ultravioleta           |
| Módulo RTC              | DS1307                            | Controle de data e horário                 |
| Sensor de energia       | INA219                            | Monitoramento de tensão e corrente         |
| Módulo de armazenamento | MicroSD                           | Armazenamento local dos dados              |
| Anemômetro              | —                                 | Medição da velocidade do vento             |
| Pluviômetro             | —                                 | Medição da precipitação                    |
| Banco de baterias       | 3 × 18650, 3,7 V e 2.200 mAh cada | Armazenamento de energia                   |
| Conversor DC/DC         | Step-Up                           | Elevação da tensão para 5 V                |
| Painel solar            | —                                 | Alimentação e recarga do banco de baterias |

---

## 🔌 Pinagem e Conexões

O ESP32 atua como unidade central de processamento da estação meteorológica, sendo responsável pela comunicação com os sensores e módulos periféricos.

As conexões estão organizadas principalmente em dois grupos:

- **Barramento I²C:** compartilhado por sensores e módulos que utilizam os sinais SDA e SCL.
- **Conexões individuais:** utilizadas por módulos que possuem sinais próprios de comunicação ou medição.

### Tabela de conexões

| Componente     | Pinos do ESP32    | Função                              |
| -------------- | ----------------- | ----------------------------------- |
| BME680         | GPIO 22 e GPIO 23 | Comunicação I²C                     |
| INA219         | GPIO 22 e GPIO 23 | Comunicação I²C                     |
| SCD40          | GPIO 22 e GPIO 23 | Comunicação I²C                     |
| DS1307         | GPIO 22 e GPIO 23 | Comunicação I²C                     |
| BH1750         | GPIO 22 e GPIO 23 | Comunicação I²C                     |
| Módulo MicroSD | D7, D2, D6 e D3   | Comunicação e controle do cartão SD |
| UVM-30A        | D1                | Leitura do sinal de saída           |

### Diagrama de Pinagem

\<p align="center">
&#x20; \<img src="[https://github.com/CarlosTouca/estacaoMeterologica/blob/435a500b69bacd23df8b9db047c62a8f28f74e0f/PINAGEM%20ESP%2032.png](https://github.com/CarlosTouca/estacaoMeterologica/blob/435a500b69bacd23df8b9db047c62a8f28f74e0f/PINAGEM%20ESP%2032.png)" alt="Diagrama de pinagem do ESP32" width="65%">
\</p>

---

## 🔧 Descrição dos Componentes

### 1. Banco de Baterias

O banco de armazenamento de energia é composto por três baterias do tipo 18650, ligadas em paralelo, cada uma com capacidade de 2.200 mAh e tensão nominal de 3,7 V.

Para alimentar a placa ESP32, é utilizado um módulo conversor elevador de tensão (*Step-Up DC/DC*), responsável por elevar a tensão de saída de 3,7 V para 5 V, fornecendo a alimentação necessária ao microcontrolador.

\<p align="center">
&#x20; \<img src="[https://github.com/CarlosTouca/estacaoMeterologica/blob/33c26419561a7d041c30b115eba600eff1b06110/Bateria%20e%20StepUP.png](https://github.com/CarlosTouca/estacaoMeterologica/blob/33c26419561a7d041c30b115eba600eff1b06110/Bateria%20e%20StepUP.png)" alt="Banco de baterias e conversor Step-Up" width="65%">
\</p>

### 2. Sensor SCD40

O módulo SCD40 é utilizado para monitorar a concentração de dióxido de carbono (CO₂) no ambiente. Sua comunicação com o ESP32 é realizada por meio do barramento I²C.

**Conexões:**

- `VDD`: alimentação positiva.
- `GND`: referência comum do circuito.
- `SCL`: GPIO 23 do ESP32.
- `SDA`: GPIO 22 do ESP32.

\<p align="center">
&#x20; \<img src="[https://github.com/CarlosTouca/estacaoMeterologica/blob/7235ee98b3dd74fedf7992b969f1d134b0d32eb8/SCD-40.png](https://github.com/CarlosTouca/estacaoMeterologica/blob/7235ee98b3dd74fedf7992b969f1d134b0d32eb8/SCD-40.png)" alt="Módulo sensor SCD40" width="45%">
\</p>

### 3. Sensor de UV

O sensor UVM-30A é utilizado para detectar a intensidade da radiação ultravioleta (UV), permitindo acompanhar a exposição à radiação solar.

**Conexões:**

- `VCC`: alimentação positiva.
- `GND`: referência comum do circuito.
- `OUT`: sinal de saída conectado ao pino D1 do ESP32.

\<p align="center">
&#x20; \<img src="[https://github.com/CarlosTouca/estacaoMeterologica/blob/7235ee98b3dd74fedf7992b969f1d134b0d32eb8/UVM30A.png](https://github.com/CarlosTouca/estacaoMeterologica/blob/7235ee98b3dd74fedf7992b969f1d134b0d32eb8/UVM30A.png)" alt="Sensor de radiação ultravioleta UVM-30A" width="45%">
\</p>

### 4. Sensor de Luminosidade

O sensor BH1750 é responsável por medir a intensidade luminosa do ambiente. A comunicação com o microcontrolador ocorre por meio do barramento I²C.

**Conexões:**

- `VCC`: alimentação positiva.
- `GND`: referência comum do circuito.
- `SCL`: GPIO 23 do ESP32.
- `SDA`: GPIO 22 do ESP32.

\<p align="center">
&#x20; \<img src="[https://github.com/CarlosTouca/estacaoMeterologica/blob/7235ee98b3dd74fedf7992b969f1d134b0d32eb8/bh1750.png](https://github.com/CarlosTouca/estacaoMeterologica/blob/7235ee98b3dd74fedf7992b969f1d134b0d32eb8/bh1750.png)" alt="Sensor de luminosidade BH1750" width="45%">
\</p>

### 5. Módulo RTC

O módulo DS1307 (RTC) é utilizado para realizar o controle de data e horário, permitindo associar as medições meteorológicas aos respectivos momentos de coleta.

**Conexões:**

- `VCC`: alimentação positiva.
- `GND`: referência comum do circuito.
- `SCL`: GPIO 23 do ESP32.
- `SDA`: GPIO 22 do ESP32.

\<p align="center">
&#x20; \<img src="[https://github.com/CarlosTouca/estacaoMeterologica/blob/7235ee98b3dd74fedf7992b969f1d134b0d32eb8/RTC.png](https://github.com/CarlosTouca/estacaoMeterologica/blob/7235ee98b3dd74fedf7992b969f1d134b0d32eb8/RTC.png)" alt="Módulo RTC DS1307" width="45%">
\</p>

### 6. Sensor BME680

O BME680 é um sensor ambiental responsável pela medição de temperatura, umidade relativa do ar, pressão atmosférica e parâmetros relacionados à qualidade do ar.

Sua comunicação com o ESP32 é realizada por meio do barramento I²C.

**Conexões:**

- `VCC`: alimentação positiva.
- `GND`: referência comum do circuito.
- `SCL`: GPIO 23 do ESP32.
- `SDA`: GPIO 22 do ESP32.

\<p align="center">
&#x20; \<img src="[https://github.com/CarlosTouca/estacaoMeterologica/blob/f3bb301dc5b21527d462e4f3b7fc6aa927526879/BME680.png](https://github.com/CarlosTouca/estacaoMeterologica/blob/f3bb301dc5b21527d462e4f3b7fc6aa927526879/BME680.png)" alt="Sensor ambiental BME680" width="45%">
\</p>

### 7. Conversor Step-Up DC/DC

O conversor Step-Up DC/DC é responsável por elevar a tensão fornecida pelo banco de baterias para o nível de 5 V utilizado na alimentação do ESP32.

**Conexões:**

- `Vin+`: entrada positiva proveniente do banco de baterias.
- `Vin-`: entrada negativa proveniente do banco de baterias.
- `Vout+`: saída positiva de 5 V.
- `Vout-`: saída negativa de alimentação.

\<p align="center">
&#x20; \<img src="[https://github.com/CarlosTouca/estacaoMeterologica/blob/33c26419561a7d041c30b115eba600eff1b06110/STEP%20UP.png](https://github.com/CarlosTouca/estacaoMeterologica/blob/33c26419561a7d041c30b115eba600eff1b06110/STEP%20UP.png)" alt="Conversor elevador de tensão Step-Up DC/DC" width="45%">
\</p>

### 8. Anemômetro

O anemômetro é utilizado para medir a velocidade do vento por meio dos sinais gerados durante a rotação de suas partes móveis.

**Conexões:**

- `OUT`: saída do sinal de medição.
- `GND`: referência comum do circuito.

\<p align="center">   \<img src="[https://github.com/CarlosTouca/estacaoMeterologica/blob/450d3e730df53e311bb23042a6749a540389583d/img/Anem%C3%B4metro.png](https://github.com/CarlosTouca/estacaoMeterologica/blob/450d3e730df53e311bb23042a6749a540389583d/img/Anem%C3%B4metro.png)" alt="Anemômetro utilizado na estação" width="55%"> \</p>

### 9. Pluviômetro

O pluviômetro é responsável por medir o volume de precipitação. Seu funcionamento utiliza pulsos elétricos gerados durante o mecanismo de medição da chuva.

**Conexões:**

- `SIG`: saída dos pulsos de medição da precipitação.
- `GND`: referência comum do circuito.

---

## 📐 Esquemático Eletrônico

> **Adicione aqui o esquemático completo do circuito da estação meteorológica.**

---

## 🏗️ Estrutura Mecânica

### Tripé de Sustentação

O tripé foi desenvolvido para servir como estrutura de sustentação da estação meteorológica, permitindo a fixação dos componentes e sensores necessários para a realização das medições ambientais.

\<p align="center">   \<img src="[https://github.com/CarlosTouca/estacaoMeterologica/blob/c9480429da74028363562c9c3bc3497f5529a0ad/img/Trip%C3%A9.jpeg](https://github.com/CarlosTouca/estacaoMeterologica/blob/c9480429da74028363562c9c3bc3497f5529a0ad/img/Trip%C3%A9.jpeg)" alt="Protótipo do tripé de sustentação" width="65%"> \</p>

#### Peças da estrutura

- Suporte Central Inferior
- Suporte Central Superior
- Anexos das Barras de Base
- Rosca Central
- Suporte de Cruzamento

### Estrutura da Estação

#### 1. Fotografia Ortogonal

\<p align="center">
&#x20; \<img src="[https://github.com/CarlosTouca/estacaoMeterologica/blob/7422b6f412d200abbdc28c34b7d2e18d9ec1ede4/img/FOTO%20ORTO%20ESTA%C3%87%C3%83O.jpeg](https://github.com/CarlosTouca/estacaoMeterologica/blob/7422b6f412d200abbdc28c34b7d2e18d9ec1ede4/img/FOTO%20ORTO%20ESTA%C3%87%C3%83O.jpeg)" alt="Vista ortogonal da estrutura da estação meteorológica" width="65%">
\</p>

---

## 📊 Tratamento de Dados

> **Adicione aqui informações sobre o processamento, armazenamento, transmissão e visualização dos dados meteorológicos.**


