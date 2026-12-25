# Touchline Manager 3.3.1 — projeto Android atualizado

Este projeto reconstrói somente a embalagem Android do Touchline Manager. O arquivo `app/src/main/assets/index.html` foi copiado diretamente de `assets/index.html` do APK enviado, sem editar seu conteúdo.

## Configuração
- `applicationId`: `br.com.touchline.manager` (mantido)
- `minSdk`: 23 (Android 6.0 ou superior)
- `compileSdk`: 36
- `targetSdk`: 36 (Android 16)
- Android Gradle Plugin: 8.9.1
- Gradle: 8.11.1
- Java: 17

## Gerar pelo GitHub no celular
1. Crie um repositório GitHub vazio.
2. Envie o conteúdo desta pasta para a raiz do repositório, incluindo a pasta oculta `.github`.
3. Abra a aba **Actions** e selecione **Build Touchline Manager APK**.
4. Toque em **Run workflow** (ou faça um push na branch `main`).
5. Quando terminar, abra a execução e baixe o Artifact `touchline-manager-android16-apk`.
6. Extraia o ZIP do Artifact; o APK é `app-debug.apk`.

## Instalação e assinatura
O APK debug gerado pelo GitHub será assinado com a chave debug daquele ambiente. Se o APK antigo tiver outra assinatura, o Android pode impedir a instalação por cima. Nesse caso, desinstale a versão antiga antes de instalar a nova. Isso pode apagar dados locais do app; faça backup de qualquer progresso importante antes.

## Preservação do jogo
O workflow não transforma nem recompila o HTML/JavaScript do jogo: ele apenas empacota o mesmo `index.html` no APK. A experiência ainda precisa ser testada no aparelho após a compilação, pois mudanças do Android/WebView podem afetar a exibição.
