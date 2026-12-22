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

Esta branch contém o código-fonte, não um novo APK assinado. Requer Android SDK 36, Java 17 ou 21 e Gradle 8.7 (wrapper incluído). Consulte a [documentação original](docs/en/quickstart.md).

```sh
cd android
./gradlew assembleDebug testDebugUnitTest lintDebug
```

O pacote mantém o identificador `io.opennoodoe.app`. Uma compilação com outra chave não pode ser instalada sobre o APK original sem removê-lo, o que poderá apagar dados locais. Não desinstale nem limpe dados apenas para experimentar a tradução; use ambiente de teste separado.

- [Temas](docs/en/themes.md)
- [Documentação](docs/en/quickstart.md)
- [Privacidade](docs/en/privacy.md)
- [Licença original](LICENSE) e [créditos](NOTICE)
