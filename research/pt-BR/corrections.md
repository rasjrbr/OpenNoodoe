# Correções que afetam implementações

1. Atributo DEVICE_INFO READ é 01, não 09; MOBILE_STATUS WRITE é 02, não 0A. Recalcule checksums após corrigir.
2. Bootstrap bruto `05 00 00 00 00` também é usado pela conexão oficial. Não é apenas diagnóstico de concessionária.
3. Corpo do bootstrap e DEVICE_INFO enquadrado têm offsets distintos. Payload enquadrado tem 82 bytes; descrições históricas que contam parte do cabeçalho chamam de 90. Repositório sempre identifica origem do offset.
4. App de concessionária falhou em `BluetoothSocket.connect()`. Não prova incompatibilidade posterior de analisador de dados.
5. Manipuladores SPP oficial e de concessionária configuravam zero novas tentativas imediatas de conexão. Ciclo do serviço explica diferenças de resiliência; não confunda com retransmissões ACK deste cliente.
6. Nomes MD5 são convenção de compilador, com duas exceções nos padrões históricos. Importação exige hashes exatos intencionalmente; não renomeie arquivos incompatíveis sem reescrever referências CFG.
7. JPEG inclui byte final da posição em MD5 e CRC. Não é RGB565 bruto.
8. Temperaturas usam Fahrenheit com sinal. C2 é evento de movimento, não velocidade. C3 0=OFF, 1=ON. Firmware armazenado no OQC não é necessariamente versão em execução.
9. Tamanho máximo derivado do enquadramento (11818) difere do bloco alinhado escolhido (11816). DONE pode demorar mais que ACKs individuais.
10. CFG somente de fundo pode transferir com sucesso sem classificação como relógio. Sessões DATA de navegação precisam persistir entre atualizações.

[Índice](README.md) · [English](../en/corrections.md) · [한국어](../ko/corrections.md)
