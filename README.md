# Estação Metereológica
## Introdução
Estação meteorológica desenvolvida pelo GPADS

As estações meteorológicas de baixo custo representam uma alternativa acessível e eficiente para o monitoramento das condições climáticas. Por meio de sensores eletrônicos, esses equipamentos permitem coletar informações importantes, como temperatura, umidade do ar, pressão atmosférica e outras variáveis meteorológicas. Esses dados contribuem para compreender melhor as características climáticas no Agreste e Sertão, mas também acompanhar possíveis mudanças nas condições do tempo. Nesse contexto, está sendo realizada a instalação e desenvolvimento de estações meteorológicas de baixo custo em cidades do interior de Pernambuco, como Jataúba, Serra Talhada e Caruaru. A iniciativa busca ampliar o acesso a informações meteorológicas locais, permitindo a coleta de dados diretamente nessas localidades. Além de contribuir para o desenvolvimento de pesquisas e estudos climáticos, o projeto pode auxiliar a população, os agricultores e outros setores que dependem das condições do tempo em suas atividades.

## Resumo de funcionamento

A estação meteorológica é composta por um microcontrolador ESP32, responsável por processar os dados coletados pelos sensores e enviá-los para um dashboard, onde as informações podem ser visualizadas e acompanhadas. O sistema monitora oito variáveis: umidade, temperatura, concentração de CO₂, luminosidade, índice UV, pressão atmosférica, velocidade do vento (anemômetro) e volume de chuva (pluviômetro). Sua alimentação energética é realizada por um conjunto de três baterias de 2.200 mAh, recarregadas por meio de uma placa solar. Dessa forma, a estação utiliza energia solar para manter seu funcionamento e realizar o monitoramento contínuo das condições ambientais.

## Componentes e Materiais

| Componente | Especificação |
|---|---|
| ESP32 | Microcontrolador responsável pelo processamento e envio dos dados |
| BME680 | Sensor de temperatura, umidade, pressão atmosférica e gases |
| SCD40 | Sensor de concentração de CO₂ |
| BH1750 | Sensor de luminosidade |
| UVM-30A | Sensor de radiação ultravioleta (UV) |
| DS1307 | Módulo de relógio de tempo real (RTC) |
| INA219 | Sensor de tensão e corrente elétrica |
| Módulo MicroSD | Armazenamento local de dados |
| Anemômetro | Medição da velocidade do vento |
| Pluviômetro | Medição do volume de precipitação |
| Baterias 18650 | Três células de 3,7 V e 2200 mAh cada |
| Conversor Step-Up DC/DC | Elevação da tensão para 5 V |
| Painel solar | Alimentação e recarga do banco de baterias |

## Descrição das pinagens e conexões

A estação meteorológica utiliza um ESP32 como unidade central de processamento, responsável pela comunicação com os sensores e módulos periféricos. As conexões estão organizadas principalmente em dois grupos: o barramento I²C, compartilhado por vários sensores, e as conexões individuais utilizadas pelos módulos de medição.

### Conexões dos sensores e módulos

| Função  | Pino D | Destino |
| ------------- | ------------- | -------------|
| BME680  | D22 e D23| |Dados de Temperatura|
| INA219  | D22 e D23  |Dados de consumo|
| SCD40  | D22 e D23  |Dados de CO2|
| DS1307  | D22 e D23  |Módulo RTC|
| BH1750 | D22 e D23  |Dados de luminosidade|
| Módulo MicroSD  | D7;D2;D6;D3  |Controle e registro de cartão SD|
|UVM-30A| D1 |Intensidade de UV|

<p align="center">
<img src="https://github.com/CarlosTouca/estacaoMeterologica/blob/435a500b69bacd23df8b9db047c62a8f28f74e0f/PINAGEM%20ESP%2032.png" alt="Descrição da imagem" width="30%">
</p>

## Descrição de componentes

### BANCO DE BATERIAS

O banco de armazenamento de energia é composto por três baterias do tipo 18650, ligadas em paralelo, cada uma com capacidade de 2.200 mAh e tensão nominal de 3,7 V. Para alimentar a placa ESP32, é utilizado um módulo conversor elevador de tensão (Step-Up DC/DC), responsável por elevar a tensão de saída de 3,7 V para 5 V, fornecendo a alimentação necessária ao microcontrolador.

<p align="center">
<img src="https://github.com/CarlosTouca/estacaoMeterologica/blob/33c26419561a7d041c30b115eba600eff1b06110/Bateria%20e%20StepUP.png" alt="Descrição da imagem" width="50%">
</p>

### MÓDULO SCD 

* `VDD` e `GND` GND comum e alimentação
* `SCL`: **GPIO 23** da ESP32
* `SDA`: **GPIO 22** da ESP32
 
<p align="center">
<img src="https://github.com/CarlosTouca/estacaoMeterologica/blob/7235ee98b3dd74fedf7992b969f1d134b0d32eb8/SCD-40.png" alt="Descrição da imagem" width="30%">
</p>

### SENSOR DE UV

* `VCC` e `GND` GND comum e alimentação
* `OUT`: **D1** da ESP32

<p align="center">
<img src="https://github.com/CarlosTouca/estacaoMeterologica/blob/7235ee98b3dd74fedf7992b969f1d134b0d32eb8/UVM30A.png" alt="Descrição da imagem" width="30%">
</p>

### SENSOR DE LUMINOSIDADE

* `VCC` e `GND` GND comum e alimentação
* `SCL`: **GPIO 23** da ESP32
* `SDA`: **GPIO 22** da ESP32

<p align="center">
<img src="https://github.com/CarlosTouca/estacaoMeterologica/blob/7235ee98b3dd74fedf7992b969f1d134b0d32eb8/bh1750.png" alt="Descrição da imagem" width="30%">
</p>

### MÓDULO RTC

* `VCC` e `GND` GND comum e alimentação
* `SCL`: **GPIO 23** da ESP32
* `SDA`: **GPIO 22** da ESP32

<p align="center">
<img src="https://github.com/CarlosTouca/estacaoMeterologica/blob/7235ee98b3dd74fedf7992b969f1d134b0d32eb8/RTC.png" alt="Descrição da imagem" width="30%">
</p>

### SENSOR DE TEMPERATURA
<p align="center">
<img src="https://github.com/CarlosTouca/estacaoMeterologica/blob/f3bb301dc5b21527d462e4f3b7fc6aa927526879/BME680.png" alt="Descrição da imagem" width="30%">
</p>

* `VCC` e `GND` GND comum e alimentação
* `SCL`: **GPIO 23** da ESP32
* `SDA`: **GPIO 22** da ESP32

### CONVERSOR STEP-UP DC/DC

* `Vin-` / `Vin+`: bateria de **3,7V**
* `Vout-` / `Vout+`: saída de **5V** para ESP32

<p align="center">
<img src="https://github.com/CarlosTouca/estacaoMeterologica/blob/de5a84e3e91d0f47f6d15b0e3b600a844731b66a/STEP%20UP.png" alt="Descrição da imagem" width="30%">
</p>

### ANEMÔMETRO 

* `OUT`
* `GND` 

<p align="center">
<img src="https://github.com/CarlosTouca/estacaoMeterologica/blob/450d3e730df53e311bb23042a6749a540389583d/img/Anem%C3%B4metro.png" alt="Descrição da imagem" width="40%">
</p>

### PLUVIÔMETRO

* `SIG`
* `GND` 

## Tripé de Sustentação

<p align="center">
<img src="https://github.com/CarlosTouca/estacaoMeterologica/blob/c9480429da74028363562c9c3bc3497f5529a0ad/img/Trip%C3%A9.jpeg" alt="Descrição da imagem" width="40%">
</p>

### Peças

     * Suporte Central Inferior
     
     * Suporte Central Superior
     
     * Anexos das Barras de Base
     
     * Rosca Central
     
     * Suporte de Cruzamento


## Estrutura da Estação

### 1. Foto Ortogonal

<p align="center">
<img src="https://github.com/CarlosTouca/estacaoMeterologica/blob/7422b6f412d200abbdc28c34b7d2e18d9ec1ede4/img/FOTO%20ORTO%20ESTA%C3%87%C3%83O.jpeg" alt="Descrição da imagem" width="40%">
</p>

## Esquemático completo



## Tratamento de Dados


