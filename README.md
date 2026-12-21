# Bedrock

Bedrock är en anteckningsapp för macOS och Windows. Anteckningarna är vanliga markdown-filer i en mapp på din dator. Det finns inget konto och ingen molntjänst, och filerna går att öppna i vilken annan editor som helst.

![Bedrock i mörkt läge med en anteckning om en vandring, filträd, kalender och bakåtlänkar](docs/editor.webp)

[Ladda ner senaste versionen](https://github.com/huglab-dev/bedrock-md-releases/releases/latest)

## Kom igång

En samling anteckningar kallas ett vault, och ett vault är en vanlig mapp. Du kan börja på fem sätt:

- **Skapa ett nytt vault.** Börja tomt eller från en vaultmall med färdiga mappar och mallar.
- **Öppna en mapp med markdown.** Bedrock läser filerna som redan finns och ändrar ingenting förrän du redigerar.
- **Öppna ett Obsidian-vault.** Bedrock läser inställningarna i `.obsidian`, till exempel mapp och format för daily notes, var nya filer och bilagor hamnar, typsnitt och CSS-snippets. Inställningarna ändras aldrig, så du kan använda Obsidian och Bedrock på samma vault.
- **Importera från OneNote.** Välj `.one`-, `.onetoc2`- eller `.onepkg`-filer, eller en anteckningsbok som du har laddat ner från OneDrive. Anteckningsböcker och avsnitt blir mappar och varje sida blir en markdown-fil. Bilder och bifogade filer följer med. Importen sker helt offline.
- **Gå med i ett delat vault** som någon annan har bjudit in dig till.

## Funktioner

![Översikt över Bedrock: egenskaper, wikilänkar och todos i anteckningarna, synk med git, stöd för Obsidian-vault och kortkommandon för att öppna, söka, dagens anteckning, grafvy, kommandopalett och snabbanteckning](docs/funktioner.webp)

### Skriva
- Live preview: markdown visas formaterad medan du skriver, och syntaxen syns bara på raden där markören står.
- Egenskapspanel för frontmatter, med datum, status och taggar som du redigerar direkt.
- Kodblock med färgning för de vanligaste språken.
- Tabeller, klickbara checkboxar och inbäddade bilder.
- Bifoga filer av alla typer genom att dra in dem eller klistra in dem.
- Mallar för enskilda anteckningar och för hela mappar, till exempel ett nytt projekt med färdig struktur.

### Länka
- `[[Wikilänkar]]` med förslag medan du skriver.
- Backlinks som visar vilka anteckningar som länkar hit.
- Byter du namn på en anteckning uppdateras alla länkar till den.
- Grafvy som visar hur anteckningarna hänger ihop.

### Varje dag
- Daily notes med kalender. Klicka på en dag för att öppna eller skapa dagens anteckning.
- Oavklarade todos flyttas med till nästa dag.
- En todo-panel samlar öppna uppgifter från hela vaultet.
- Snabbanteckning från vilken app som helst med ⌃⌥mellanslag (Ctrl+Alt+mellanslag på Windows).

### Hitta
- Sök i alla anteckningar.
- Öppna anteckningar med ⌘O (Ctrl+O på Windows) och nå alla kommandon från kommandopaletten.
- Taggar, bokmärken, senaste filer och en disposition över rubrikerna i anteckningen.
- Flikar, och sortering av filträdet på namn, ändringsdatum eller skapandedatum.

### Dela och synka
- Synka vaultet med git mot GitHub eller GitLab.
- Delade vault: när två personer har ändrat i samma anteckning slås ändringarna ihop ord för ord.

### Anpassa och exportera
- Ljust och mörkt läge, färdiga teman, egna färger, typsnitt och CSS-snippets.
- Färger på mappar i filträdet.
- Exportera en anteckning som HTML eller skriv ut den.

## Installera

### macOS

1. Ladda ner `Bedrock_<version>_aarch64.zip` från [senaste versionen](https://github.com/huglab-dev/bedrock-md-releases/releases/latest).
2. Packa upp filen och flytta `Bedrock.app` till Program.
3. Första gången: högerklicka på Bedrock i Program och välj Öppna, och sedan Öppna igen i dialogen. Säger macOS att appen inte kan öppnas, gå till Systeminställningar → Integritet och säkerhet och klicka på Öppna ändå.

   Samma sak i Terminal:

   ```bash
   xattr -dr com.apple.quarantine /Applications/Bedrock.app
   ```

Det behövs bara en gång. Bedrock är signerad med ett eget certifikat men inte notariserad av Apple, och därför frågar macOS vid första starten.

### Windows

1. Ladda ner `Bedrock_<version>_x64-setup.exe` från [senaste versionen](https://github.com/huglab-dev/bedrock-md-releases/releases/latest).
2. Kör filen. Bedrock installeras för din användare, så det behövs inte admin, och hamnar i Start.
3. Första gången: säger Windows "Windows skyddade datorn", välj **Mer information** och sedan **Kör ändå**. Installeraren är inte kodsignerad än, därför varnar SmartScreen.

Avinstallera under Inställningar → Appar → Installerade appar.

## Uppdateringar

Bedrock söker efter nya versioner en gång per dygn. När det finns en ny version visas en notis där du väljer Installera och starta om eller Senare. Under Inställningar → Om kan du söka manuellt eller stänga av den automatiska kollen.

Alla versioner är signerade med samma certifikat. macOS känner därför igen appen efter en uppdatering, och behörigheter som du har gett den finns kvar.

På Windows sparas och synkas allt innan uppdateringen installeras. Installeraren stänger Bedrock, visar ett förloppsfönster och startar appen igen. Varje uppdatering kontrolleras mot samma signatur som på Mac.

## Systemkrav

- macOS 13 eller senare på en Mac med Apple Silicon.
- Windows 10 eller 11, 64-bitars (x64). WebView2 följer med Windows 11 och installeras automatiskt på Windows 10 om den saknas.
