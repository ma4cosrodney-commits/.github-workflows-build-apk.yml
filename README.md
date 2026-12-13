# .github-workflows-build-apk.yml

name: Construir APK ROKKNESS

on:
  workflow_dispatch:
  push:
    paths:
      - "*.zip"
      - ".github/workflows/build-apk.yml"

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Obter projecto
        uses: actions/checkout@v4

      - name: Preparar Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Preparar Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.7"

      - name: Preparar Android SDK
        uses: android-actions/setup-android@v3

      - name: Extrair projecto
        id: localizar
        run: |
          ZIP=$(find . -maxdepth 2 -name "*.zip" | head -n 1)
          if [ -z "$ZIP" ]; then
            echo "ZIP do projecto não encontrado"
            exit 1
          fi

          mkdir projecto
          unzip -q "$ZIP" -d projecto

          DIR=$(find projecto -name settings.gradle -printf '%h\n' | head -n 1)
          if [ -z "$DIR" ]; then
            echo "settings.gradle não encontrado"
            exit 1
          fi

          echo "dir=$DIR" >> "$GITHUB_OUTPUT"

      - name: Construir APK
        run: |
          gradle -p "${{ steps.localizar.outputs.dir }}" --no-daemon assembleDebug

      - name: Guardar APK
        uses: actions/upload-artifact@v4
        with:
          name: ROKKNESS-APK
          path: projecto/**/app/build/outputs/apk/debug/*.apk
          if-no-files-found: error
