# Instalação e reprodução do projeto

## Estado atual

A estrutura foi preparada para receber o firmware e os arquivos de desenvolvimento. O repositório público consultado não apresentava código-fonte do firmware na raiz; portanto, este documento não inventa um procedimento de compilação ou gravação.

## Quando o firmware for adicionado

Preencher esta página com:

1. Modelo exato da placa ESP32 e revisão.
2. Versão do Arduino IDE ou PlatformIO utilizada.
3. Versão do framework/ESP32 core.
4. Bibliotecas e versões necessárias.
5. Arquivo principal do projeto.
6. Configurações de rede e dashboard (usar arquivo de exemplo sem credenciais reais).
7. Procedimento de compilação.
8. Procedimento de gravação.
9. Procedimento de validação após inicialização.

## Boas práticas

- Não versionar senhas de Wi-Fi, tokens ou chaves de API.
- Fornecer um arquivo `config.example.h` com valores fictícios e instruções.
- Registrar versões de bibliotecas para facilitar a reprodução.
- Manter logs de teste sem dados pessoais ou credenciais.
