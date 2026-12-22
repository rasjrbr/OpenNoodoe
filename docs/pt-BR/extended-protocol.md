# Referência do protocolo estendido

Estas codificações explicam a pesquisa e auxiliam a compreensão de clientes independentes. A política atual do OpenNoodoe não transmite navegação, clima, POI, grupo, chamadas, SMS, notificações ou escritas/testes OQC.

## Navegação

A pesquisa identificou o requisito de manter uma tarefa DATA persistente no local 0100; as atualizações `08 NOTIFY` referenciam arquivos enviados por ID numérico. Não se encerra a tarefa após cada frame de navegação. O trabalho de 2026-09-03 identificou este requisito de vida útil: BEGIN/DONE por frame descartava o contexto da sessão. Imagens incluem nomes de ruas rasterizados e vistas de mapa/conversão; `ContentGenerator.navigationRoads` usa PNGs transparentes 251×77 e 265×92. O app publicado não tem provedor de mapas, motor de rotas ou serviço de navegação ao vivo.

## Clima

`09 WRITE` tem 51 bytes: comprimento de localização UTF-8 de 1 byte + 32 bytes de localização preenchida por zeros, AQI u16, temperatura atual i16, condição u16 e três pares (temperatura i16, condição u16). Temperaturas em **Fahrenheit**, mesmo quando a interface mostra Celsius. Condição 0–8. Limite de 32 bytes de UTF-8, não 32 caracteres arbitrários.

## POI e grupo

POI `06 NOTIFY`: tipo u8 (1–9), X/Y i16 com sinal, ID de lugar u32. Tipos 1–3 mantêm o ID fornecido; outros codificam 0. Membro `07 NOTIFY`: ID do membro u16 (0–64), X/Y i16. Grupo DATA BEGIN armazena timeout u32 nos bytes 0–3 do ID de conteúdo. Interpretação das coordenadas depende do renderizador; aceitar a transferência não representa implementação universal do POI.

## Notificações e botões

`15 WRITE`: três strings prefixadas por comprimento (u16 comprimento em bytes + bytes): ID ASCII do app, nome UTF-8, texto UTF-8. `13 WRITE`: status u8 e chamador UTF-8 string16. `14 WRITE`: chamador e mensagem UTF-8 string16.

`C4` é amostra de diagnóstico OQC, não fluxo de botões comuns sempre ativo demonstrado: flags u8 + sensor de luz u32. Bits abaixo. O produto não inicia modo de teste OQC para receber botões. `C1/C2/C3/C5/C6` constam em Comandos.

## 08 NOTIFY — 42 bytes

| Offset | Tipo | Campo |
|---:|---|---|
| 0 | u32 | Distância |
| 4 / 6 | u16 / u8 | Quantidade de blocos / ícone |
| 7 / 9 / 11 / 13 / 15 | u16 cada | IDs de próxima conversão / rua atual / próxima rua / geral / melhor enquadramento |
| 17 / 19 | u16 cada | X/Y do melhor enquadramento |
| 21 / 23 / 25 | u16 cada | ID do mapa 2D / X / Y |
| 27 / 29 | u16 cada | X/Y da próxima conversão |
| 31 / 32 | u8 cada | Booleanos de condução à esquerda / modo noturno |
| 33 / 35 | u16 / u8 | Limite de velocidade / unidade |
| 36 / 37 | u8 / u16 | Booleano de câmera próxima / distância |
| 39 / 41 | u16 / u8 | Ângulo / ícone após conversão |

O último campo está no offset 41.

## Flags C4

| Bit | Significado |
|---:|---|
| 0 | POWER_ON |
| 1 | POWER_OFF |
| 2 | UP |
| 3 | ENTER |
| 4 | DOWN |
| 5 | MFI_ENABLED |

Fonte: [CandidatePayloads](../../android/app/src/main/java/io/opennoodoe/app/protocol/CandidatePayloads.java), [OqcTestSample](../../android/app/src/main/java/io/opennoodoe/app/protocol/OqcTestSample.java).

[English](../en/extended-protocol.md) · [한국어](../ko/extended-protocol.md) · [Índice](../../README.pt-BR.md)
