# Temas compilados e criação

Um tema de painel é um **layout de widgets JSON e recursos raster**. Não é necessariamente um bitmap único. O pacote transferido contém um `<MD5>.cfg` e os recursos `<MD5>.jpg` / `<MD5>.png` declarados. O CFG é JSON UTF-8 com `files` e `configuration.widgets`. `files` lista nomes de imagens, não o próprio CFG. O ID do conteúdo da criação é o MD5 bruto de 16 bytes dos bytes exatos do CFG.

Alterar espaços no CFG muda sua identidade. Renomear a imagem sem reescrever referências rompe o pacote. Substituir bytes de imagem exige novo MD5, nome, referências de widgets, `files`, CFG serializado e MD5 do CFG. MD5 é a identidade de conteúdo do dispositivo, não assinatura de segurança.

## Regras de importação

`importCreationZip` lê entradas .cfg/.jpg/.png, achata componentes de pastas, rejeita nomes-base duplicados, confere nomes de 32 caracteres hexadecimais contra os bytes, exige exatamente um CFG e resolve todas as entradas de `files[]`. Payloads não declarados e declarações duplicadas falham. Limite: 256 arquivos aceitos e 64 MiB de dados aceitos expandidos. O importador não instala ZIPs Creation/appData de origem. O APK não inclui compilador de recursos oficiais.

O detector identifica ClockDigitWidget/WatchHandWidget como relógio (0200); SpeedDigitWidget/SpeedNeedleWidget/SpeedBarWidget/OdometerWidget/BatteryWidget como velocímetro (0400). Tipos misturados são rejeitados. BackgroundWidget sozinho não identifica um tema de relógio. Reconhecedores de clima/POI permanecem no código de pesquisa, mas a política do produto rejeita esses locais.

## Criar pacote próprio

Crie a configuração de widgets e suas imagens e use [pack_theme.py](../../examples/pack_theme.py). A ferramenta calcula hashes das imagens locais, reescreve recursivamente referências exatas de nomes de arquivo, cria `files`, calcula o hash de CFG e grava ZIP determinístico. Não busca temas nem transforma uma ilustração arbitrária em renderizador completo de relógio. Forneça as listas de imagens e o layout de widgets necessários ao desenho.

O esquema abaixo registra campos e formas de listas recuperados de pacotes compilados de relógio/velocímetro; não inclui artes extraídas. Fundos de tela cheia são 480×480. O tamanho das imagens de glifos depende do widget; não redimensione cada recurso para 480×480.

Modelos importados podem ser personalizados no app: fundo JPEG qualidade 92, recoloração de glifos, visibilidade de período/dia da semana, cor/tipo de barra de velocidade. Depois das alterações, reconstrói hashes e referências CFG. Modelos e temas criados ficam no armazenamento privado do app. O aplicativo não inclui modelos e não tem permissão de Internet.

A ordem de transferência acompanha a construção original de Java HashMap (chave `creation` para CFG, nome sem extensão para imagens), não a regra "CFG é sempre o arquivo 1". `officialCreationOrder` é a origem desse comportamento de compatibilidade; registre `TRANSFER_FILE_ORDER` ao comparar clientes.

| Widget | Campos / forma |
|---|---|
| BackgroundWidget | `imageType: "single"`, `images: [filename]` |
| ClockDigitWidget | `format`, `digitImages` (10), `punctuationImages`, `monthImages`, `periodImages`, `weekdayImages` |
| DateWidget | `format`, `centerX`, `centerY`, mesmas listas de glifos; período 2, dia da semana 7 |
| SpeedDigitWidget | `images` (10 imagens de dígitos) |
| SpeedBarWidget | `speedBarColor`, `speedBarType` |
| OdometerWidget | `images` (10), `positions` (6 objetos com x/y inteiros) |

```json
{
  "files": ["<image-md5>.jpg", "<digit-md5>.png"],
  "configuration": {
    "widgets": [
      {"name": "BackgroundWidget", "imageType": "single", "images": ["<image-md5>.jpg"]}
    ]
  }
}
```

Este fragmento ilustra o contêiner, não um relógio completo.

Fonte: [ContentGenerator](../../android/app/src/main/java/io/opennoodoe/app/ContentGenerator.java), [ThemeRepository](../../android/app/src/main/java/io/opennoodoe/app/ThemeRepository.java), [ThemeAuthoringOptions](../../android/app/src/main/java/io/opennoodoe/app/ThemeAuthoringOptions.java).

[English](../en/themes.md) · [한국어](../ko/themes.md) · [Índice](../../README.pt-BR.md)
