# Bedrock

Bedrock är en markdown-app för macOS som läser och skriver ett befintligt Obsidian-vault direkt på din dator.

Det här repot innehåller bara färdiga versioner av appen. Källkoden finns inte här.

## Installera

1. Ladda ner `Bedrock_<version>_aarch64.zip` från [senaste versionen](https://github.com/huglab-dev/bedrock-md-releases/releases/latest).
2. Packa upp zip-filen och flytta `Bedrock.app` till mappen **Program**.
3. Första gången du öppnar appen: högerklicka på Bedrock i Program och välj **Öppna**, och sedan **Öppna** igen i dialogen. Om macOS säger att appen inte kan öppnas, gå till **Systeminställningar → Integritet och säkerhet** och klicka på **Öppna ändå**.

   Du kan också göra samma sak i Terminal:

   ```bash
   xattr -dr com.apple.quarantine /Applications/Bedrock.app
   ```

Det här behövs bara en gång. Appen är signerad med ett eget certifikat och inte notariserad av Apple, och därför frågar macOS vid den första starten.

Bedrock kräver macOS 13 eller senare och en Mac med Apple Silicon.

## Uppdateringar

Bedrock söker efter nya versioner en gång per dygn. När en ny version finns visas en notis med valen **Installera och starta om** och **Senare**. Du kan också söka manuellt under **Inställningar → Om**. Där kan du även stänga av den automatiska kollen.

Alla versioner är signerade med samma certifikat. macOS känner därför igen appen efter en uppdatering, och behörigheter som du har gett den ligger kvar.
