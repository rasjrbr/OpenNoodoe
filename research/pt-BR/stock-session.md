# Sessão com firmware original de 2026-08-31

Contexto: AK550 SAA1AA(KR), PCBA SR0701, firmware em execução 5.16, recursos 5.14, boot 0.15. MAC, série, PIN e ODO específicos foram omitidos.

App recebeu quatro respostas DEVICE_INFO completas de 82 bytes, duas respostas RIDING_STATUS bem-sucedidas de 11 bytes e duas leituras OQC bem-sucedidas de 139 bytes. Três escritas MOBILE_STATUS tiveram sucesso. Dez escritas de notificação tiveram sucesso e proprietário informou exibição visível. Quinze comandos de luz deram oito sucessos e sete respostas de estado inválido.

Comportamento de luz correlacionado à ignição: chave ON retornou status 5/estado 0; após C3=0, comandos ON/OFF retornaram status 0 e estado solicitado, com operação visível. Nenhum comando conectado nessa sessão precisou retransmitir sequência ou falhou na análise de frames. Isso estabelece protocolo celular/firmware original, independente de CFW.

Campo de firmware no bloco de fabricação diferia da versão em execução de DEVICE_INFO. Leia DEVICE_INFO atualizado ao informar compatibilidade. Unidades de duração de parada não foram estabelecidas; mantenha inteiro bruto.

[Índice](README.md) · [English](../en/stock-session.md) · [한국어](../ko/stock-session.md)
