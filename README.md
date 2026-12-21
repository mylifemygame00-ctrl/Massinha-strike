# Massinha Strike — Android

Projeto inicial para empacotar o jogo HTML como aplicativo Android usando Capacitor.

## O que foi preparado

- Correção do sorteio de chuva por partida: 45% de chance de chover, com início e duração aleatórios.
- A chuva e o áudio são desligados ao terminar/sair da partida; o cronômetro do clima não continua no lobby.
- Arte de capa integrada ao menu.
- Workflow do GitHub Actions para gerar um APK de depuração instalável.

## Gerar o APK pelo GitHub

1. Crie um repositório no GitHub e envie todos os arquivos desta pasta para a branch `main`.
2. Abra a aba **Actions** e execute **Build Massinha Strike APK** (ou aguarde o build após o push).
3. Quando terminar, abra a execução e baixe o artefato `massinha-strike-debug-apk`.
4. Extraia o ZIP do artefato e instale `app-debug.apk` no Android. Talvez seja necessário autorizar a instalação de apps dessa origem.

## Build local (opcional)

Requer Node.js, Java 21 e Android SDK configurado:

```bash
npm install
npx cap add android
npx cap sync android
cd android
./gradlew assembleDebug
```

APK: `android/app/build/outputs/apk/debug/app-debug.apk`.

## Observações

- O APK de depuração é adequado para testes e instalação manual. Para publicar na Play Store, gere um build de release assinado com uma chave própria.
- O jogo original carrega Three.js de um CDN externo (`cdnjs.cloudflare.com`); portanto, a primeira execução precisa de internet para carregar essa biblioteca. A arte de capa já está incluída localmente.
