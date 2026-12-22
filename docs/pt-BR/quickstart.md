# Compilação e instalação

Android 6.0/API 23 ou superior; SDK 36; Java 17 ou 21; Gradle 8.7 (wrapper incluído); Android Gradle Plugin 8.5.2. Defina `ANDROID_HOME` e `JAVA_HOME` e execute em `android/`:

```sh
./gradlew testDebugUnitTest lintDebug assembleDebug
```

No Windows, use `gradlew.bat`. A primeira compilação baixa Gradle e dependências. APK de depuração: `app/build/outputs/apk/debug/app-debug.apk`. Abra `android/` diretamente no Android Studio. O AGP 8.5.2 emite aviso de suporte ao compileSdk 36; esta versão preserva a cadeia de ferramentas existente.

## Versão assinada

Crie seu próprio repositório de chaves fora do Git e um arquivo local de propriedades:

```properties
storeFile=/absolute/path/to/your-key.p12
storePassword=YOUR_PASSWORD
keyAlias=upload
keyPassword=YOUR_PASSWORD
```

Não envie o arquivo ou chave ao Git. `storeFile` pode ser relativo ao arquivo de propriedades.

```sh
./gradlew -PopenNoodoeSigningProperties=/absolute/path/keystore.properties testReleaseUnitTest lintRelease assembleRelease bundleRelease
```

APK: `app/build/outputs/apk/release/app-release.apk`. AAB: `app/build/outputs/bundle/release/app-release.aab`. O AAB serve para envio ao Google Play, não é APK instalável. Compilações release exigem assinatura explícita, habilitam R8/redução de recursos e rejeitam temas incorporados.

## Instalação

Insira o APK original de Releases no instalador do Android ou use `adb install -r OpenNoodoe-0.10.1.apk`. Autorize Dispositivos próximos; Android 11 e anteriores usam localização para descoberta Bluetooth. Selecione o painel pareado e conecte. Encerre primeiro a conexão do app oficial.

Atualizações preservam dados somente se o identificador do pacote e certificado coincidem. Compilações de teste anteriores usavam outra chave; Android rejeita atualização sobre elas. Exporte os dados que deseja antes de alterar identidade da instalação.

SHA-256 do certificado publicado originalmente:
`d7b967bbf20a445c30c7852929880c9178c9e70f18e463944bbac32acd20b8d6`

Compare o APK baixado com `SHA256SUMS.txt` e inspecione certificado usando `apksigner verify --print-certs` do SDK. O fork não dispõe dessa chave; uma compilação local usa assinatura própria.

[English](../en/quickstart.md) · [한국어](../ko/quickstart.md) · [Índice](../../README.pt-BR.md)
