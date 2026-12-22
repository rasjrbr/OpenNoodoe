# Notas de pesquisa da comunicação original

Reconstrução das notas originais voltada à implementação, reconciliada com o Java publicado. Distingue a comunicação do celular da UART interna e dos trabalhos de firmware. Exemplos em `protocol/` são sintéticos, sem identificadores de proprietários.

| Data / nota original | Análise e resultado | Referência |
|---|---|---|
| 2026-08-30 official-app-static-audit, PROTOCOL, DOSSIER-ERRATA | App oficial Android 2.1.14/código 579: bootstrap SPP, serializadores de sequência/comando, comandos, conversão de conteúdo; correção de atributos de solicitação e vetores de checksum | [Enquadramento](../../docs/pt-BR/framing.md), [Comandos](../../docs/pt-BR/commands.md), [Correções](corrections.md) |
| 2026-08-31 opennoodoe-live-validation | AK550 original 5.16 / recursos 5.14: informações do dispositivo, condução, leituras de fabricação, hora do celular, notificações e respostas de luz dependentes da ignição | [Sessão original](stock-session.md) |
| 2026-09-01 official-app-runtime | Artefatos de compilação e transmissão de Creation em execução; diferença entre appData de origem e pacotes CFG/imagens compilados | [Temas](../../docs/pt-BR/themes.md) |
| 2026-09-02 field-gallery-theme-media | Sufixo de posição e identidade da galeria, blocos de 11816 bytes, DONE tardio; falha de classificação de tema apenas de fundo | [Resultados de conteúdo](content-findings.md) |
| 2026-09-02 measured-transfer-state-machine | Correlação comando/tarefa, contabilização de progresso, etapas da transferência e limites de registros | [Transferência](../../docs/pt-BR/file-transfer.md) |
| 2026-09-03 s24-v061-live-validation | Tarefa DATA persistente de navegação; reconhecimento do renderizador de radar; interpretação apenas parcial dos marcadores POI | [Protocolo estendido](../../docs/pt-BR/extended-protocol.md) |
| 2026-09 escopo do produto / código posterior | Armazenamento confirmado da galeria, eventos imediatos de ignição mais leituras serializadas de estado, política de importação de temas | [Arquitetura](../../docs/pt-BR/architecture.md) |

## O que a pesquisa contém e o que não contém

O lado do celular foi implementado contra **firmware original**, não contornado com comunicação exclusiva de firmware personalizado. A pesquisa UART interna `F5` refere-se à comunicação painel↔módulo. O caminho original do celular tem próprias camadas de sequência `5A FF` e comando `A5 5A`.

Resultados disponíveis: handshake, serializadores/analisadores de comandos, estado de transações, identidades CRC/MD5, conversão de fotos, esquemas de widgets compilados, registros em execução e respostas selecionadas ao vivo. Strings UUID BLE do APK foram catalogadas, mas não foi localizada captura GATT nRF Connect estabelecendo serviço de dados original ativo. Extratos Android btsnooz preservados contêm eventos de conexão/HCI, não fluxo completo de payload RFCOMM de fotos/temas. Registros de protocolo do aplicativo forneceram evidência de payload; alguns registros de frames grandes têm somente prefixo e CRC.

Estudou-se transporte/sessão de navegação, mas este repositório não entrega geração de rotas nem produto de navegação. Identidade/coordenadas POI não totalmente esclarecidas. Conteúdo de bateria C6 e unidades de duração de parada não decodificados. SR1.0 legado e cliente GATT original genérico não implementados. Pesquisa separada de firmware/flash/sistema de arquivos/boot pertence a [noodoe_cfw](https://github.com/SerialSniffyHeck3r/noodoe_cfw), não a este código Android.

[English](../en/README.md) · [한국어](../ko/README.md)
