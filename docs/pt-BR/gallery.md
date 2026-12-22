# Posições e substituição na galeria

As posições 1–6 correspondem aos bytes 0–5 do payload. `ContentGenerator.gallery` decodifica a imagem, recorta centralmente para 480×480 em RGB565, codifica JPEG qualidade 80 e acrescenta a posição indexada a partir de zero como **um byte depois do JPEG**. O arquivo transmitido é JPEG comprimido acrescido desse byte, não framebuffer RGB565 bruto.

Calcule MD5 sobre o JPEG **incluindo o byte de posição acrescentado**. O nome é `<md5>.jpg`. A regra CRC32 abrange o byte, seguido de zeros apenas para cálculo. Assim, a mesma foto em posições diferentes tem identidades de conteúdo distintas.

`installGallery` constrói manifesto da galeria a partir de payloads de posições confirmadas localmente, substituindo somente a posição selecionada. O ID do conteúdo da galeria é MD5 dos nomes de arquivo concatenados em ordem de posição. Envia transação FILE no local 0600 usando a identidade usual de nome MD5. IDs de transferência contam arquivos na transação, não são marcador de posição JPEG.

Pré-visualizações locais são rascunhos editáveis. `GallerySlotStore` preserva separadamente bytes transmitidos confirmados em `gallery-committed`. Uma prévia alterada não pode substituir o payload confirmado antes de concluir o envio. Por isso, falhas de substituição não alteram mais silenciosamente o manifesto de outros slots. Após sucesso de DONE, payload selecionado e estado de envio são confirmados localmente. Posições antigas migram para armazenamento conforme necessário.

O cliente não consegue reconstruir fotos instaladas de outro celular e ausentes do armazenamento local. O manifesto registra o que este app conhece; não há protocolo implementado de download de toda a galeria do painel.

Exemplo: substituir posição 6 acrescenta `05`, calcula hash dos novos bytes, reconstrói identidade ordenada e envia BEGIN/control/data/terminate/DONE. Um registro de campo usou blocos 11816 + 11816 + 883 bytes; último byte era marcador. DONE observado levou cerca de 6,8 segundos, motivando limite de tarefa de 20 segundos.

Fonte: [ContentGenerator.gallery](../../android/app/src/main/java/io/opennoodoe/app/ContentGenerator.java), [GallerySlotStore](../../android/app/src/main/java/io/opennoodoe/app/GallerySlotStore.java), `installGallery` em [NoodoeService](../../android/app/src/main/java/io/opennoodoe/app/NoodoeService.java).

[English](../en/gallery.md) · [한국어](../ko/gallery.md) · [Índice](../../README.pt-BR.md)
