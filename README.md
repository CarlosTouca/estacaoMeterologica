# Plano de testes

Esta pasta organiza os testes futuros. Não há resultados presumidos: cada teste deve ser executado e registrado antes de ser marcado como aprovado.

## Testes unitários por módulo

- [ ] BME680: comunicação, leitura e plausibilidade de temperatura/umidade/pressão.
- [ ] SCD40: comunicação, leitura e estabilização de CO₂.
- [ ] BH1750: comunicação e resposta a diferentes condições de iluminação.
- [ ] UVM-30A: leitura elétrica, faixa válida e correlação com referência adequada.
- [ ] DS1307: retenção e consistência de data/hora.
- [ ] INA219: leitura comparada com instrumento de referência.
- [ ] MicroSD: criação, gravação, leitura e recuperação de arquivo.
- [ ] Anemômetro: contagem/medição comparada com método de referência.
- [ ] Pluviômetro: contagem/volume comparado com procedimento de referência.

## Testes de integração

- [ ] Inicialização conjunta dos módulos.
- [ ] Operação simultânea do barramento I²C.
- [ ] Envio ao dashboard.
- [ ] Comportamento após perda e retorno da comunicação.
- [ ] Registro local e consistência temporal.
- [ ] Operação com alimentação solar/bateria.
- [ ] Reinicialização e recuperação após interrupção de energia.

## Modelo de registro

| Campo | Valor |
|---|---|
| Identificador do teste | |
| Data e hora | |
| Estação/revisão de hardware | |
| Versão do firmware | |
| Componente/funcionalidade | |
| Condições do ensaio | |
| Instrumento de referência | |
| Resultado observado | |
| Critério de aprovação | |
| Status (aprovado/reprovado/pendente) | |
| Responsável | |
| Evidências (foto/log) | |
