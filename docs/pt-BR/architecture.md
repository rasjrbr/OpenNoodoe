# Arquitetura e mapa do código-fonte

`MainActivity` vincula-se a `NoodoeService`; `HomeScreen` renderiza snapshots e encaminha ações. O serviço controla o socket Bluetooth, o ciclo de leitura, um executor de comandos serializado e um agendador. Uma notificação de dispositivo conectado em primeiro plano torna a conexão visível. O código de interface nunca lê o socket.

As gerações de conexão invalidam trabalhos enfileirados para um socket antigo. As escritas de saída compartilham um bloqueio. A espera pelo ACK da sequência e pela resposta do aplicativo são separadas. `SequenceStreamDecoder` lida com a fragmentação do fluxo; `processCommand` atualiza o estado imediatamente; `signalCommandReply` libera quem espera a resposta correspondente. Transferências obtêm posse exclusiva dos comandos para que a consulta de estado não se intercale com transações de arquivos.

`VehicleTelemetry` usa tempos monotônicos de atualização e limpa a velocidade após transição de ignição. O último ODO armazenado em cache fica separado. Isso evita apresentar ON/OFF ou velocidade de uma conexão anterior como estado atual. O serviço consulta informações de condução a cada segundo quando ocioso e informações do dispositivo a cada 30 segundos; eventos C3 recebidos são processados imediatamente.

`ProductCommandPolicy` constitui a fronteira de saída. Permitidos: 02/04/0E WRITE; 05/0C/11/16 READ vazio; negociações FILE 0A WRITE de 27 bytes para 0200/0400/0600; 0B/0D WRITE correspondentes à tarefa FILE ativa e local permitido. Métodos históricos de apoio de navegação, notificações e manutenção original continuam como referência, mas a interface/política não expõe suas escritas. O instalador CFW não está incluído.

Não há bibliotecas externas em execução, análise de dados, backend de contas nem permissão de Internet. Os seletores de arquivos do Android fornecem fotos e ZIPs. Os idiomas da interface usam recursos XML. `LicenseDialog` exibe offline o aviso MIT de autoria/permissão; `PrivacyPolicyDialog` exibe a política local.

A verificação de compilação inclui testes existentes de codec, correlação de respostas, política, atualidade da telemetria, persistência da galeria, catálogo de modelos e luz de boas-vindas. Exemplos independentes comparam também os vetores de protocolo com as mesmas classes Java, sem Android.

| Componente | Fonte |
|---|---|
| Ciclo de vida / ações | [MainActivity](../../android/app/src/main/java/io/opennoodoe/app/MainActivity.java) |
| Interface | [HomeScreen](../../android/app/src/main/java/io/opennoodoe/app/HomeScreen.java) |
| Conexão / filas / transações | [NoodoeService](../../android/app/src/main/java/io/opennoodoe/app/NoodoeService.java) |
| Primitivas / analisadores / política | [protocol/](../../android/app/src/main/java/io/opennoodoe/app/protocol/) |
| Conversão de fotos / temas | [ContentGenerator](../../android/app/src/main/java/io/opennoodoe/app/ContentGenerator.java) |
| Persistência de temas | [ThemeRepository](../../android/app/src/main/java/io/opennoodoe/app/ThemeRepository.java) |
| Dados confirmados da galeria | [GallerySlotStore](../../android/app/src/main/java/io/opennoodoe/app/GallerySlotStore.java) |
| Estado atual versus obsoleto | [VehicleTelemetry](../../android/app/src/main/java/io/opennoodoe/app/VehicleTelemetry.java) |
| Idioma / aparência | [AppLanguageSettings](../../android/app/src/main/java/io/opennoodoe/app/AppLanguageSettings.java), [UiThemeSettings](../../android/app/src/main/java/io/opennoodoe/app/UiThemeSettings.java) |
| Testes | [src/test](../../android/app/src/test/) |

[English](../en/architecture.md) · [한국어](../ko/architecture.md) · [Índice](../../README.pt-BR.md)
