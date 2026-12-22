# Solução de problemas

| Sintoma | Verificação |
|---|---|
| Dispositivo ausente | Pareie nas configurações do Android; autorize Bluetooth/Dispositivos próximos; selecione endereço pareado. Descoberta de scanner BLE não é o seletor SPP. |
| Falha ao conectar socket | Feche sessões de outro celular/app oficial. Confirme pareamento e endereço. Diferencie falha de socket de análise do bootstrap bruto. |
| Socket aberto, sem resposta enquadrada | Capture primeiro solicitação bruta 05 e resposta 85. Não encapsule bootstrap em 5A FF. Confira detecção SR1.5. |
| Todos comandos rejeitados | Confira READ=01/WRITE=02, comprimento little-endian e checksum aditivo restrito ao payload. |
| ACK recebido, tempo limite de operação | ACK externo não é resposta de comando. Confira IDs de comando/tarefa/transferência e respostas tardias. |
| Velocidade congelada ou ON/OFF persistente | Inspecione respostas 0C e eventos C3. Valores com mais de 5 segundos devem desaparecer. A transferência pausa consultas. |
| Luz de boas-vindas status 5 | Confira ignição: 5.16 rejeita comando no estado ON. |
| Falha em substituir foto | Confira byte final da posição, novo MD5, identidade ordenada e payloads locais confirmados versus rascunhos. |
| ZIP rejeitado | Exige CFG nomeado por MD5, imagens declaradas nomeadas por MD5, sem nomes-base duplicados, tipo de widget válido. Creation/appData é outro formato. |
| Tema transferido, sem relógio | CFG somente de fundo não é relógio; inspecione ClockDigitWidget/WatchHandWidget e referências. |
| 0B status 21 | Arquivo existente; pule dados/terminate, mas conclua tarefa com DONE. |
| Atualização APK rejeitada | Incompatibilidade pacote/certificado; compare certificado, não nome exibido. |

Sequência útil de registros: bootstrap bruto → DEVICE_INFO → índices TX/RX → IDs comando/tarefa/transferência → TRANSFER_MANIFEST/TRANSFER_FILE_ORDER → progresso por arquivo → DONE. Registros de frames grandes podem conter somente prefixo e CRC, não payload completo. Não os chame de capturas HCI brutas.

Ao relatar problema inclua versão app, celular/Android, versões firmware/recursos do painel, comando/status e contexto. Substitua MAC, série, PIN, endereços e nomes pessoais de arquivos por marcadores antes de publicar.

[English](../en/troubleshooting.md) · [한국어](../ko/troubleshooting.md) · [Índice](../../README.pt-BR.md)
