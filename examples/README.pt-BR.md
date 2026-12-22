# Exemplos executáveis

Somente biblioteca padrão Python 3.9+; conferência Java exige JDK 17+ (`JAVA_HOME` ou PATH). Execute da raiz:

```sh
python examples/protocol.py
python examples/protocol.py --decode "5a ff 14 00 00 00 00 00 00 a5 5a 05 01 00 00 00 00 00 00 fb"
python -m unittest discover -s examples -v
python examples/check_java.py
```

`protocol.py` fornece comandos internos, sequências externas, ACKs, CRC32 com preenchimento, payloads negociação/controle/dados e sufixo da galeria. Sem acesso a rádio: serviço Android implementa socket/leitor/retransmissões/transações. Vetores JSON/TSV incluem hora, condução, etapas da galeria e informações de dispositivo. Todos os vetores e troca anotada são **sintéticos**, não capturas HCI. Arquivo de teste `abc` não é foto real.

`ProtocolCheck.java` compila com classes reais Java de produção e compara 12 vetores, CRCs, negociação, enquadramento apenas ACK e comprimento de navegação. Detecta diferenças entre Python de referência e serializador Android. Testes Python exercitam frames malformados, hashes de posição, pacotes determinísticos e rejeição de ZIP corrompido.

## Empacotar tema próprio

Prepare `configuration.json` com objeto de configuração de widgets (objeto com `widgets`, sem invólucro externo `files`). Coloque suas imagens JPG/PNG em pasta. Use nomes-base nos campos dos widgets.

```sh
python examples/pack_theme.py pack configuration.json my-assets my-theme.zip
python examples/pack_theme.py check my-theme.zip
```

O destino não deve existir antes. Importe o ZIP resultante no OpenNoodoe. A ferramenta gera hashes/referências de conteúdo; não cria imagens de dígitos ausentes, infere desenho de um fundo, usa compilador oficial ou baixa recursos. Confira [campos e limites](../docs/pt-BR/themes.md). O pequeno PNG gerado em testes unitários serve apenas para empacotamento, não como tema utilizável.

[English](README.md) · [한국어](README.ko.md)
