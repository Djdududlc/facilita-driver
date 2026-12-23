# Facilita Driver — Projeto Android Nativo Completo (Kotlin + Jetpack Compose)

Este diretório (`android-module/`) é um projeto **Android nativo completo em Kotlin com Jetpack Compose e Gradle**, separado da prévia web/PWA em React da raiz do repositório.

> **Aviso de transparência:** este ambiente de execução não possui JDK, Gradle nem Android SDK instalados, portanto o APK **não foi compilado aqui**. Os testes de lógica do parser e do avaliador (Uber, 99 e inDrive) e os testes unitários JUnit4 estão incluídos para você executar no Android Studio. A leitura automática **só pode ser considerada validada após testes reais no aparelho** com ofertas reais da Uber, 99 e inDrive.

## Estrutura do projeto

- `settings.gradle.kts`, `build.gradle.kts`, `gradle.properties`, `gradle/libs.versions.toml`
- `app/build.gradle.kts` (`compileSdk = 35`, `minSdk = 26`, `targetSdk = 35`, Kotlin 2.0.21, Jetpack Compose BOM 2024.10.01)
- `app/src/main/AndroidManifest.xml` (com `SYSTEM_ALERT_WINDOW`, `BIND_ACCESSIBILITY_SERVICE` somente leitura e `FOREGROUND_SERVICE_SPECIAL_USE`)
- `app/src/main/java/br/com/facilitadriver/`:
  - `domain/RideOfferModel.kt` e `domain/RideEvaluator.kt`
  - `accessibility/OfferParser.kt` (parsers dedicados para Uber, 99 e inDrive)
  - `accessibility/OfferAccessibilityService.kt` (leitura informativa + TTS pt-BR + `OfferEventBus`)
  - `overlay/FloatingOverlayService.kt` (janela flutuante arrastável com botão fechar e suporte Android 14+)
  - `storage/DriverPreferencesStore.kt` (persistência local offline em SharedPreferences/JSON)
  - `data/OfferEventBus.kt`
  - `ui/MainActivity.kt`, `ui/theme/FacilitaTheme.kt` e telas Jetpack Compose (`DashboardScreen`, `CalculatorScreen`, `MonitoringScreen`, `HistoryScreen`, `VehicleAndSettingsScreen`)
- `app/src/test/java/br/com/facilitadriver/`:
  - `UberOfferParserTest.kt`
  - `NineNineOfferParserTest.kt`
  - `InDriveOfferParserTest.kt`
  - `RideEvaluatorTest.kt`

## Como compilar e instalar no seu Motorola

1. Baixe/exporte a pasta `android-module/` para o seu computador.
2. Abra o **Android Studio** (Iguana/Ladybug/Meerkat ou superior) e clique em **Open** selecionando a pasta `android-module/`.
3. Aguarde o **Gradle Sync** baixar automaticamente o SDK 35 e as dependências (o Android Studio gera o `gradlew` automaticamente se você quiser rodar pelo terminal).
4. Execute os testes unitários:
   - Clique direito em `app/src/test` > **Run 'All Tests'** (ou no terminal: `./gradlew testDebugUnitTest`).
5. No seu **Motorola**:
   - Ative **Opções do desenvolvedor** (*Configurações > Sobre o telefone > toque 7x em Número da versão*).
   - Ative **Depuração USB** e conecte o cabo ao computador.
6. No Android Studio, selecione o Motorola na barra superior e clique em **Run (▶)** — ou gere o arquivo em **Build > Build Bundle(s) / APK(s) > Build APK(s)** e copie o `app-debug.apk` para instalar no aparelho.

## Configurações obrigatórias no Motorola após instalar

1. Abra o **Facilita Driver > Monitor**.
2. Marque **Aceito leitura somente informativa**.
3. Toque em **Abrir Acessibilidade** > **Apps baixados** > **Facilita Driver — Leitura de Ofertas** > **Ativar**.
4. Volte ao app e toque em **Abrir Sobreposição** > permita **Exibir sobre outros apps** para o Facilita Driver.
5. **Importante em aparelhos Motorola:** em *Configurações > Apps > Facilita Driver > Uso da bateria*, selecione **Irrestrito** para o Android não encerrar o serviço de monitoramento ou a janela flutuante em segundo plano.
6. Toque em **Testar janela flutuante na tela** antes de testar com Uber, 99 e inDrive reais.
