# Comandos e payloads

Os offsets começam no **payload do comando interno**, após o cabeçalho de 10 bytes. `u16/u32` são little-endian. Status nas respostas normalmente é `u16` no offset 0. Um ACK externo confirma recebimento; só a resposta correspondente descreve o status da operação.

`0C READ` retorna velocidade atual, ODO e ignição. `C2` informa movimento/parada, não velocidade numérica, e agenda leitura de estado. `C3` atualiza a ignição imediatamente e agenda nova leitura de estado. O app também solicita estado a cada segundo quando ocioso, serializa solicitações e pausa consultas durante transferências. Dados expiram após 5 segundos; desconexão limpa leituras ao vivo. Último ODO salvo fica separado da telemetria ao vivo.

`02 WRITE` transporta a hora local sem campo de fuso horário. Bytes de data: ano−2000, mês 1–12, dia, hora, minuto, segundo; dia da semana segunda=1 … domingo=7. A implementação envia precisão GPS FF e disponibilidade de mapa 1. `C5` solicita novo pacote de hora.

`04 WRITE` tem oito bytes fixos, seguidos de comprimento/nome UTF-8 e byte de notificação na navegação. Comprimento em bytes, máximo 58; nome vazio emite FF em vez de zero. Consulte `sendPreferencePacket` para padrões da interface e campos preservados.

`0E WRITE` recebe um byte (0 desligado, 1 ligado). Resposta tem u16 status mais byte de estado. Firmware 5.16 pode retornar status 5 com ignição ON. A política de luz permite três ativações em espera, desliga após 120 segundos e reinicia o contador quando a ignição liga. Esses são valores da política do app, não propriedades BLE.

O app permite apenas comandos marcados App. ODO e informações de fabricação são somente leitura. Codificadores de referência em outros trechos não substituem `ProductCommandPolicy`.

## IDs (hex)

| ID | Atributo | Função | Escopo |
|---|---|---|---|
| 02 | WRITE | Estado do celular / hora | App |
| 04 | WRITE | Preferências | App |
| 05 | READ | Dados do dispositivo | App |
| 06 / 07 | NOTIFY | POI / grupo | Referência |
| 08 | NOTIFY | Navegação | Referência |
| 09 | WRITE | Clima | Referência |
| 0A | WRITE | Negociação de tarefa | App: FILE relógio/velocímetro/galeria |
| 0B | WRITE | Controle de arquivo | App: tarefa ativa correspondente |
| 0C | READ | Condução / ODO | App |
| 0D | WRITE | Dados de arquivo | App: tarefa ativa correspondente |
| 0E | WRITE | Luz de boas-vindas | App |
| 11 | READ | Registro de fabricação/OQC | App |
| 12 | WRITE | Modo de teste OQC | Referência |
| 13 / 14 / 15 | WRITE | Chamada / SMS / notificação de app | Referência |
| 16 | READ | Perfil do painel | App; pode retornar resposta curta/não suportada |

## 05 REPLY — 82 bytes

| Offset | Tipo / bytes | Campo |
|---:|---|---|
| 0 | u16 | Status |
| 2 / 4 | u16 cada | Firmware major/minor |
| 6 | u8 | Protocolo major nibble alto, minor nibble baixo |
| 7 | u8 | Versão do hardware |
| 8 | 6 bytes | MAC, inverter bytes para exibição |
| 14 / 16 | u16 cada | Boot major/minor |
| 18 / 20 | u16 cada | Recursos major/minor |
| 22 | 16 bytes | Bits de idiomas suportados |
| 38 / 39 | u8 cada | ID de recurso / ID de pacote de idioma |
| 40 | ASCII[10] | Modelo |
| 50 | u16 | Velocidade máxima |
| 52 | ASCII[18] | Série do veículo |
| 70 | u8 | Tipo de veículo |
| 71 / 73 | u16 cada | PIN / série de motor |
| 75 | ASCII[6] | PCBA |
| 81 | u8 | Painel padrão |

## 0C REPLY — 11 bytes

| Offset | Tipo | Campo |
|---:|---|---|
| 0 | u16 | Status |
| 2 | u8 | Ignição: 0 OFF, 1 ON, demais desconhecidos |
| 3 | u32 | Contador bruto de hodômetro |
| 7 | u16 | Duração de parada |
| 9 / 10 | u8 cada | Velocidade máxima / atual |

## 02 WRITE — 12 bytes

| Offset | Tipo | Campo |
|---:|---|---|
| 0–5 | u8 cada | Ano−2000, mês, dia, hora, minuto, segundo |
| 6 | u8 | Dia da semana 1–7 |
| 7 / 8 / 9 | u8 cada | Estado GPS / Internet / precisão GPS |
| 10 / 11 | u8 cada | Bateria do celular / disponibilidade de mapa |

## 04 WRITE

| Offset | Tipo | Campo |
|---:|---|---|
| 0 / 1 / 2 | u8 cada | Unidade de distância / temperatura / formato de hora |
| 3 / 4 | u8 cada | Booleano de luz de boas-vindas / brilho |
| 5 / 6 / 7 | u8 cada | Painel padrão / idioma / desligamento |
| 8 | u8 | Contagem de bytes do nome UTF-8 ou FF para vazio |
| 9 | N bytes | Nome (ausente para FF) |
| 9+N | u8 | Notificar na navegação |

## 11 REPLY — 139 bytes

| Offset | Tipo / bytes | Campo |
|---:|---|---|
| 0 | u16 | Status |
| 2 / 18 / 36 | ASCII[16] / [18] / [6] | Número de peça / série / PCBA |
| 42 / 54 | ASCII[12] / [10] | Texto MAC / modelo |
| 64 | u16 | PIN |
| 66 | u32[10] | Limiares de iluminação |
| 106 / 108 | u16 cada | Velocidade máxima / idioma |
| 110 / 112 | u16 cada | Firmware major/minor |
| 114 | ASCII[16] | Número do conjunto |
| 130 | u16 | Versão do painel |
| 132 / 133 / 134 | u8 cada | Unidade / tipo / pacote de idioma |
| 135 | u16 | Série do motor |
| 137 / 138 | u8 cada | ID de recurso / ID de painel |

## Eventos do dispositivo

| ID | Payload / ação |
|---|---|
| C1 | Primeiros 2 bytes: criação primeiro/segundo plano |
| C2 | Evento movimento/parada; agendar 0C READ |
| C3 | Primeiro byte: ignição 0/1; atualizar imediatamente e solicitar 0C |
| C4 | Flags OQC:u8 + sensor de luz:u32; ver protocolo estendido |
| C5 | Dispositivo solicita hora do celular; enviar 02 WRITE |
| C6 | Bytes de bateria; app registra sem interpretar campos |

Fonte: [DeviceInfo](../../android/app/src/main/java/io/opennoodoe/app/protocol/DeviceInfo.java), [RidingStatus](../../android/app/src/main/java/io/opennoodoe/app/protocol/RidingStatus.java), [OqcData](../../android/app/src/main/java/io/opennoodoe/app/protocol/OqcData.java), [CandidatePayloads](../../android/app/src/main/java/io/opennoodoe/app/protocol/CandidatePayloads.java), [VehicleTelemetry](../../android/app/src/main/java/io/opennoodoe/app/VehicleTelemetry.java), [WelcomeLightPolicy](../../android/app/src/main/java/io/opennoodoe/app/WelcomeLightPolicy.java).

[English](../en/commands.md) · [한국어](../ko/commands.md) · [Índice](../../README.pt-BR.md)
