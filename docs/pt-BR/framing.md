# Enquadramento e confirmações

Todos os inteiros multibyte são little-endian. Os offsets incluem os bytes de identificação. O comprimento externo inclui cabeçalho, payload e checksum; o interno conta apenas o payload do comando. Nenhum dos dois é a UART interna `F5 | CMD | LEN | ... | XOR`.

Frames somente ACK têm 9 bytes sem checksum. Os índices do celular vão de 0–127 e do dispositivo de 128–255. Retransmissões preservam índice e bytes. O cliente avança ao receber ACK correspondente e retorna 127→0 / 255→128. Confirma pacotes duplicados recebidos sem encaminhar duas vezes os comandos. Respostas podem transportar ACKs associados. O emissor usa limite de ACK de 3 segundos, com duas tentativas ao todo.

Use atributos de solicitação `READ=01` ou `WRITE=02`, não `READ|REPLY` ou `WRITE|REPLY`. Correlacione respostas de comandos separadamente dos ACKs externos. Vários comandos internos podem compartilhar um payload externo. O decodificador de fluxo armazena leituras fragmentadas, busca `5A FF`, verifica limites do comprimento e checksum antes de encaminhar.

## Sequência externa

| Offset | Bytes | Campo |
|---:|---:|---|
| 0 | 2 | `5A FF` |
| 2 | 2 | Comprimento total; máximo 11844 |
| 4 | 1 | Controle: ACK=40, RESET=10 (hex) |
| 5 | 1 | Índice do pacote remetente |
| 6 | 1 | Índice confirmado do par |
| 7 | 1 | Sessão: 0 controle, 1 dados de arquivos |
| 8 | 1 | Opaco/reservado; escritor 0, leitor aceita outros valores |
| 9 | N | Comandos internos; máximo 11834 bytes |
| 9+N | 1 | `(-sum(payload)) & 255`, existe somente se N > 0 |

## Comando interno

| Offset | Bytes | Campo |
|---:|---:|---|
| 0 | 2 | `A5 5A` |
| 2 | 1 | ID do comando |
| 3 | 1 | READ=01, WRITE=02, WRITE_MULTIPLE=06, REPLY=08, NOTIFY=10 (hex) |
| 4 | 2 | Reservado; escritor zero |
| 6 | 4 | Comprimento do payload |
| 10 | N | Payload |

```text
Raw TX:     05 00 00 00 00
Inner READ: a5 5a 05 01 00 00 00 00 00 00
First TX:   5a ff 14 00 00 00 00 00 00 a5 5a 05 01 00 00 00 00 00 00 fb
ACK #128:   5a ff 09 00 40 01 80 00 00
```

Fonte: [SequenceFrame](../../android/app/src/main/java/io/opennoodoe/app/protocol/SequenceFrame.java), [SequenceStreamDecoder](../../android/app/src/main/java/io/opennoodoe/app/protocol/SequenceStreamDecoder.java), [CommandFrame](../../android/app/src/main/java/io/opennoodoe/app/protocol/CommandFrame.java), [ReplyExpectation](../../android/app/src/main/java/io/opennoodoe/app/protocol/ReplyExpectation.java).

[English](../en/framing.md) · [한국어](../ko/framing.md) · [Índice](../../README.pt-BR.md)
