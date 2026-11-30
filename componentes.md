# Componentes e sensores

Este documento reúne as funções atribuídas aos módulos na documentação pública do projeto. Confirme os modelos e datasheets dos componentes realmente montados antes de utilizar os dados em cálculos ou manutenção.

| Módulo | Grandeza/função | Interface registrada | Estado da documentação |
|---|---|---|---|
| ESP32 | Aquisição, processamento e comunicação | — | Unidade central indicada |
| BME680 | Temperatura, umidade, pressão e parâmetros de qualidade do ar | I²C | Pinos I²C indicados |
| SCD40 | CO₂ | I²C | Pinos I²C indicados |
| BH1750 | Iluminância | I²C | Pinos I²C indicados |
| UVM-30A | Sinal relacionado à radiação UV | Analógica, indicada como D1 | GPIO/faixa elétrica a confirmar |
| DS1307 | Data e hora (RTC) | I²C | Pinos I²C indicados |
| INA219 | Tensão e corrente | I²C | Listado na tabela de pinagem |
| MicroSD | Registro local | SPI presumido pelo tipo de módulo | Mapeamento dos sinais pendente |
| Anemômetro | Velocidade do vento | Não especificada | Modelo/interface pendentes |
| Pluviômetro | Precipitação | Não especificada | Modelo/interface pendentes |

## Observações técnicas

- O BME680 mede temperatura, umidade, pressão e resistência de gás. Não deve ser descrito como um medidor direto e seletivo de CO₂.
- O SCD40 é o módulo indicado para medição de CO₂.
- BH1750 mede iluminância, normalmente expressa em lux; isso não é o mesmo que luminosidade em sentido genérico.
- A leitura do UVM-30A deve ser interpretada conforme a versão do sensor e sua documentação. Não converta diretamente a tensão em índice UV sem caracterização/calibração apropriada.
- O INA219 não é sensor meteorológico; sua utilidade é acompanhar parâmetros elétricos do sistema.
- RTC e MicroSD são módulos auxiliares, não sensores ambientais.

## Cadastro recomendado por componente

Para cada unidade, registrar: fabricante, modelo/revisão, tensão de alimentação, interface, endereço (quando aplicável), pinos, biblioteca/versão, faixa de medição, precisão, procedimento de calibração e data da última verificação.
