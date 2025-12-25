# Android WebView App

Este projeto foi gerado automaticamente pelo WebToAPK Builder.

## Como compilar

### Opção 1: GitHub Actions (Recomendado)

1. Crie um novo repositório no GitHub
2. Faça upload de todos os arquivos deste projeto
3. Vá em "Actions" no seu repositório
4. Clique em "Build Android APK"
5. Clique em "Run workflow"
6. Após concluir, baixe os APKs em "Artifacts"

### Opção 2: Android Studio

1. Abra o Android Studio
2. File > Open > Selecione esta pasta
3. Aguarde o Gradle sincronizar
4. Build > Generate Signed Bundle / APK
5. Selecione APK e siga as instruções

### Opção 3: Linha de comando

```bash
# Linux/Mac
chmod +x gradlew
./gradlew assembleRelease

# Windows
gradlew.bat assembleRelease
```

O APK será gerado em: `app/build/outputs/apk/release/`

## Estrutura do Projeto

```
├── app/
│   ├── src/main/
│   │   ├── java/          # Código Kotlin
│   │   ├── res/           # Recursos (layouts, ícones, cores)
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── .github/workflows/     # GitHub Actions
├── gradle/
├── build.gradle
└── settings.gradle
```
