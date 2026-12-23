# Compilar o APK do Facilita Driver SOMENTE pelo celular Motorola (sem PC)

Este guia gera o **APK nativo verdadeiro (Kotlin + Jetpack Compose)** usando o **GitHub Actions na nuvem** — tudo pelo navegador Chrome do seu Motorola.

## Opção mais rápida (direto pelo botão do AI Studio)

1. Clique no botão **GitHub** que aparece aqui no chat e envie este projeto para um repositório seu no GitHub (pode ser privado ou público).
2. Abra o repositório no **Chrome do seu Motorola**.
3. Toque na aba **Actions**.
4. Se aparecer um aviso de workflows, toque em **I understand my workflows, go ahead and enable them**.
5. Selecione **Build Facilita Driver APK** > toque em **Run workflow** > **Run workflow** (botão verde).
6. Aguarde cerca de 3 a 6 minutos até ficar com o ícone **verde** (os testes unitários da Uber, 99, inDrive e RideEvaluator e a compilação do APK rodam automaticamente).
7. Role até o final da página da execução em **Artifacts**.
8. Toque em **`FacilitaDriver-debug-apk`** para baixar o ZIP do APK.
9. Extraia o arquivo `app-debug.apk` no gerenciador de arquivos do Motorola e toque nele para instalar (se pedir, permita *Instalar apps desconhecidos* para o app Arquivos/Chrome).

## Opção alternativa (pelo arquivo ZIP `facilita-driver-android.zip`)

1. No app web, abra **Android / Overlay** e toque em **Baixar projeto Android (.zip)**.
2. Crie um repositório vazio no GitHub pelo navegador.
3. Extraia o ZIP no celular e envie os arquivos (mantendo `.github/workflows/build-android-apk.yml` na raiz do repositório) — ou envie via **GitHub Mobile / web**.
4. Vá em **Actions > Build Facilita Driver APK > Run workflow** e baixe o artefato `FacilitaDriver-debug-apk`.

## Depois de instalar no Motorola

1. Abra o **Facilita Driver > Monitor**.
2. Marque o consentimento de leitura informativa.
3. Ative **Acessibilidade > Apps baixados > Facilita Driver**.
4. Permita **Sobrepor a outros apps**.
5. Em *Configurações > Apps > Facilita Driver > Uso da bateria*, marque **Irrestrito**.
6. Teste com ofertas reais da **Uber**, **99** e **inDrive**.
