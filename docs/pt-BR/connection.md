# Conexão com firmware original

O caminho implementado é: firmware original AK550 Noodoe 5.16 / recursos 5.14 → Bluetooth Classic → RFCOMM/SPP seguro → bootstrap bruto → frames SR1.5. UUID SPP: `00001101-0000-1000-8000-00805F9B34FB`. A UART interna do painel é uma conexão separada.

O nome normalmente segue `KYMCO Noodoe` com sufixo específico. A seleção usa o endereço pareado, não um identificador iBeacon. O cliente exige `BOND_BONDED`, cancela descoberta, abre `createRfcommSocketToServiceRecord(SPP_UUID)` e chama `connect()` em um worker. Pareie no diálogo do Android; o aplicativo não implementa tratamento de códigos de pareamento nem presume um PIN universal.

Não existe negociação de MTU BLE neste caminho. RFCOMM é um fluxo de bytes: uma leitura pode conter um frame parcial ou vários frames. Esta implementação não envia token de conta Noodoe nem desafio de nuvem.

## Handshake

1. Conecte o socket RFCOMM seguro ao endereço pareado selecionado.
2. Envie exatamente `05 00 00 00 00` sem invólucro de sequência.
3. Leia o cabeçalho de cinco bytes `85 <length:u32le>` e exatamente `length` bytes adicionais. O cliente pula o primeiro byte do payload; o restante é o corpo bruto da informação do dispositivo.
4. Analise firmware, protocolo e hardware. `supportsFramedProtocol()` aceita protocolo major ≥1, ou major 0 com hardware diferente de zero / firmware major ≥4. Os comandos do SR1.0 legado não são implementados.
5. Inicie o leitor de sequência e emita `DEVICE_INFO` enquadrado (`05 READ`). Operações seguintes de hora, estado e preferências usam a fila serializada.

Offsets do corpo bruto: firmware major/minor 0/2, protocolo compactado 4, hardware 5, MAC invertido 6; versões opcionais de boot/recurso 12/14/16/18, bytes de idioma 20. O prefixo de status de dois bytes da resposta enquadrada está ausente.

## Descobertas BLE

Análise estática do APK encontrou os UUIDs abaixo. São candidatos de biblioteca, não uma captura GATT da AK550 original. As propriedades de características, Write Without Response, modo de pareamento e MTU ATT negociado não são estabelecidos por essas strings. A implementação Android funcional usa SPP.

| Símbolo da biblioteca | UUID |
|---|---|
| Serviço SPPLE | `14839ac4-7d7e-415c-9a42-167340cf2339` |
| Output | `8b00ace7-eb0b-49b0-bbe9-9aee0a26e1a3` |
| Input | `0734594a-a8e7-4b1a-a6b1-cd5243059a57` |
| InputCredit | `ba04c4b2-892b-43be-b69c-5d13f2195392` |
| OutputCredit | `e06d5efb-4f4a-45c0-9eb1-371ae5a14ad4` |

Fonte: [NoodoeService.java](../../android/app/src/main/java/io/opennoodoe/app/NoodoeService.java), [DeviceInfo.java](../../android/app/src/main/java/io/opennoodoe/app/protocol/DeviceInfo.java).

[English](../en/connection.md) · [한국어](../ko/connection.md) · [Índice](../../README.pt-BR.md)
