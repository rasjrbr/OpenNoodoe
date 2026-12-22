# OpenNoodoe — Português (Brasil)

[English](README.md) · [한국어](README.ko.md) · [Licença MIT](LICENSE)

Localização não oficial em português brasileiro do [OpenNoodoe](https://github.com/SerialSniffyHeck3r/OpenNoodoe), desenvolvido por Veritas Studio / SerialSniffyHeck3r. Preserva integralmente a licença MIT e os créditos originais.

O aplicativo Android se conecta ao painel KYMCO Noodoe original por Bluetooth clássico (SPP), sem conta, servidor ou substituição do firmware. Permite enviar fotos para seis posições, importar e personalizar temas compilados de relógio e velocímetro, ler informações do veículo e consultar o hodômetro somente em leitura. Também permite sincronizar a hora e configurar a luz de boas-vindas e outras preferências suportadas.

A alteração é exclusivamente de idioma/interface; não habilita navegação, clima ou encaminhamento de notificações, que permanecem pesquisas do upstream. Não altera comandos, proteções ou políticas.

## Uso

Com o veículo estacionado, faça o pareamento Bluetooth pelo Android e selecione o painel no app. Em **Gerenciamento do dispositivo → Idioma**, escolha **Português (Brasil)**. O idioma é também selecionado automaticamente quando o sistema está em português.

Em **Fotos**, escolha uma posição e uma imagem, recorte e selecione **Enviar ao painel**. O envio pode substituir a foto existente na posição. Em **Biblioteca de temas**, importe um modelo compilado que você tenha autorização para usar. O app não distribui temas oficiais ou de terceiros.

Em **Informações do sistema**, os controles de diagnóstico têm rótulos em português ou inglês. Valores de firmware, identificadores e registros de protocolo mantêm seu formato técnico.

## Compilação

Esta branch contém o código-fonte, não um novo APK assinado. Requer Android SDK 36, Java 17 ou 21 e Gradle 8.7 (wrapper incluído). Consulte a [documentação de compilação em português](docs/pt-BR/quickstart.md).

```sh
cd android
./gradlew assembleDebug testDebugUnitTest lintDebug
```

O pacote mantém o identificador `io.opennoodoe.app`. Uma compilação com outra chave não pode ser instalada sobre o APK original sem removê-lo, o que poderá apagar dados locais. Não desinstale nem limpe dados apenas para experimentar a tradução; use ambiente de teste separado.

- [Compilação e instalação](docs/pt-BR/quickstart.md)
- [Conexão original](docs/pt-BR/connection.md)
- [Enquadramento e confirmações](docs/pt-BR/framing.md)
- [Comandos](docs/pt-BR/commands.md)
- [Transferência de arquivos](docs/pt-BR/file-transfer.md)
- [Galeria](docs/pt-BR/gallery.md)
- [Temas](docs/pt-BR/themes.md)
- [Protocolo estendido](docs/pt-BR/extended-protocol.md)
- [Arquitetura](docs/pt-BR/architecture.md)
- [Solução de problemas](docs/pt-BR/troubleshooting.md)
- [Privacidade](docs/pt-BR/privacy.md)
- [Notas de pesquisa](research/pt-BR/README.md)
- [Exemplos](examples/README.pt-BR.md)
- [Código Android](android/README.pt-BR.md)
- [Histórico de alterações](CHANGELOG.pt-BR.md)
- [Licença original](LICENSE) e [créditos](NOTICE)
