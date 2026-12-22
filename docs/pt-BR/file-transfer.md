# Transferência de arquivos

Sequência: `0A BEGIN → [0B UPDATE → blocos 0D → 0B UPDATE_TERMINATE] por arquivo → 0A DONE`. Tipo FILE 2 e local-alvo. O ID de tarefa fica estável durante a transação; o ID de transferência identifica cada arquivo, começando em 1 em `transferFiles`. Comandos de controle usam sessão externa 0; dados usam sessão 1.

Tamanho total é a soma dos comprimentos originais. `0A BEGIN/DONE` esperam até 20 segundos; controle/dados esperam até 6 segundos separadamente dos limites de ACK. Uma resposta DONE atrasada não deve satisfazer uma nova tarefa: correlacione ID de comando, ID de tarefa e, para 0B/0D, ID de transferência. Status 21 no UPDATE significa arquivo existente: este cliente pula seus dados e terminate, e procede ao DONE final.

Os blocos atuais têm **11816 bytes**, e os não finais são alinhados em 4 bytes. A aritmética de enquadramento permite 11818 bytes de dados (`11834−10−6`), mas não é o tamanho escolhido pelo app. Não confunda nenhum dos valores com MTU ATT.

CRC é CRC-32/ISO-HDLC refletido padrão (`java.util.zip.CRC32`, polinômio 0xEDB88320, XOR inicial/final FFFFFFFF), calculado sobre o arquivo seguido de zeros até o comprimento ser divisível por 4. Somente o cálculo CRC inclui preenchimento; bytes transmitidos e tamanho declarado não mudam. MD5 é calculado sobre os bytes exatos originais e enviado como 16 bytes brutos, não 32 caracteres ASCII hexadecimais. Confira os vetores executáveis para entradas alinhadas e não alinhadas.

ACK de transporte, sucesso do comando, DONE da tarefa e renderização bem-sucedida do widget são distintos. Registros mostram BEGIN/FILE/COMMIT e respostas para localizar a etapa com falha. Ao falhar, o cliente tenta limpar a tarefa; nunca conclua que o último comando cujo tempo expirou não foi recebido.

## Negociação 0A — 27 bytes

| Offset | Tipo | Campo |
|---:|---|---|
| 0 / 2 / 4 | u16 cada | ID da tarefa / tipo (DATA=1, FILE=2) / local |
| 6 | u32 | Tamanho total |
| 10 | u8 | BEGIN=1, CONTINUE=2, DONE=3, REMOVE=4, RESET=5, CANCEL=6 |
| 11 | bytes[16] | ID do conteúdo |

Locais: relógio `0200`, clima `0300`, velocímetro `0400`, POI `0500`, galeria `0600`, grupo `0700` (hex). App permite apenas tarefas FILE de relógio, velocímetro e galeria.

## Controle 0B — 32 + comprimento do caminho UTF-8

| Offset | Tipo | Campo |
|---:|---|---|
| 0 / 2 / 4 | u16 cada | Tarefa / operação / ID de transferência |
| 6 | bytes[16] | Identidade MD5 ou ID do arquivo u16 + 14 zeros em tarefas DATA |
| 22 / 26 | u32 cada | CRC32 preenchido / tamanho original |
| 30 | u16 | Comprimento em bytes do caminho-alvo UTF-8 |
| 32 | bytes[N] | Caminho-alvo; sem terminador |

Operações: UPDATE=1, UPDATE_TERMINATE=2, DELETE=3.

## Dados/resposta 0D

| Direção | Offset | Tipo | Campo |
|---|---:|---|---|
| TX | 0 / 2 / 4 | u16 cada | Tarefa / ID de transferência / constante 1 |
| TX | 6 | bytes[N] | Trecho de arquivo; sem campo de offset separado |
| RX | 0 / 2 / 4 | u16 cada | Status / tarefa / ID de transferência |
| RX | 6 | 2 bytes | Reservado |
| RX | 8 / 12 | u32 cada | Palavra de bloco/progresso / bytes cumulativos |

Respostas FILE são conferidas com comprimento do bloco enviado e progresso cumulativo esperado. Algumas tarefas DATA históricas usam a primeira palavra de progresso de modo distinto; o progresso cumulativo continua sendo a contagem relevante.

| Status decimal | Significado |
|---:|---|
| 0 | Sucesso |
| 1 / 2 / 3 | Sem memória / não encontrado / não suportado |
| 5 / 6 / 8 | Estado inválido / comprimento inválido / dados inválidos |
| 10 / 13 / 14 | Tempo expirado / ocupado / erro do dispositivo |
| 15 / 16 | Erro de exclusão / cancelado |
| 21 / 23 / 24 / 25 | Existe / ID inválido / corrompido / em movimento |
| 255 | Desconhecido |

Fonte: [FileTransferPayloads](../../android/app/src/main/java/io/opennoodoe/app/protocol/FileTransferPayloads.java), `transferFiles`, `transferOne`, `sendAndAwait` em [NoodoeService](../../android/app/src/main/java/io/opennoodoe/app/NoodoeService.java).

[English](../en/file-transfer.md) · [한국어](../ko/file-transfer.md) · [Índice](../../README.pt-BR.md)
