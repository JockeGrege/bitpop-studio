# Bitpop Studio

[English](#english) | [Svenska](#svenska)

**[Open Bitpop Studio / Öppna Bitpop Studio](https://jockegrege.github.io/bitpop-studio/)**

## English

A standalone music editor in a single HTML file for creating chiptune and bitpop for your own games. The editor uses a visual tracker grid where you place notes and drum hits, build bars and shape the sound directly in the browser.

### Getting started

1. Open [Bitpop Studio](https://jockegrege.github.io/bitpop-studio/) in a modern browser. The address always shows the latest version. To run it offline, download `index.html` and open it in your browser.
2. Press Spela (Play) and lower the volume if needed.
3. Click in the grid to add notes or drum hits. Click a note again to move it up the scale, or drag it up or down to change the pitch. Hold Shift while dragging to move one octave at a time. During playback you hear the change directly in the music. On a Mac, hold Cmd and drag to copy a note or drum hit to another cell, or hold Ctrl and drag to move it. On other computers, Ctrl and drag copies. Right-click to remove it.
4. Edit the tracks' sound and effects for the selected bar. Add external sounds from Ljudbank (Sound Bank) if you like.
5. Save the project as JSON to continue editing later. The file name gets a date and time, so earlier saves are kept. Export the audio when it is finished.

### Features

- Four tracks for melody, bass, kick and snare, with tempo, solo, mute and playback.
- Arpeggio per note: major, minor, fifth, octave, sus4, seventh and dim. Hold Cmd + Option (Ctrl + Alt on other computers) and drag a note up or down.
- Tone steps for clicking and dragging: semitone, minor third, major third, fifth or the next note in the C minor scale.
- Movable boxes: drag the handle at the top of a box to pull it loose, and put one or all of them back with a click.
- Arrange, name, copy, move and repeat bars. Mark several bars to change their sound and effects together.
- Plus and minus buttons on every slider for changes of one step.
- Right-click a track name to copy all its notes and paste them into another bar.
- Built-in waveforms, volume and note length, echo, reverb, bitcrush and softness.
- Separate effects per track and bar, plus effects for the whole song.
- Stack external sound layers with their own settings and turn them on or off.
- Import sounds and tracker instruments from files or ZIP archives. Search and choose which sounds to import.
- Three colour themes and your own saved colours.
- Project files, local autosave and recovery. Also save a project file as a backup, since browser storage can be cleared.
- Export to WAV, MP3 and XM. Use WAV for game engines such as Godot, and check the loop point in the game.
- Undo (Cmd/Ctrl + Z) and redo (Cmd/Ctrl + Y), and confirmation before larger destructive changes such as clearing a bar or replacing the project.

### Sound packs and websites

The effect packs are available from the websites below. They are not included in this repository; in the local project they are kept in the `Effektpaket/` folder, which Git ignores. Download the packs you want and, if you like, collect them in a folder with the same name.

| Website | What you will find |
| --- | --- |
| [Adventure Kid](https://www.adventurekid.se/akrt/waveforms/adventure-kid-waveforms/) | AKWF, a large collection of short single-cycle waveforms for synth sounds. The chip and oscillator files are a good place to start. |
| [AKWF on GitHub](https://github.com/KristofferKarlAxelEkstrand/AKWF-FREE) | Source archive for Adventure Kid Waveforms with licence information. |
| [MilkyTracker Downloads](https://milkytracker.org/downloads/) | Instruments and sample packs for trackers, including milkypack01 in XM format. |
| [Free Wave Samples](https://freewavesamples.com/) | Recorded instruments and synths in WAV format. Check the terms of use for each sound. |

#### Supported import formats

| Type | Formats |
| --- | --- |
| Audio files (up to 64 MiB each) | WAV (`.wav`, `.wave`), MP3, OGG, FLAC, AIFF (`.aif`, `.aiff`), M4A |
| Tracker instruments and modules | XI, XM, MOD |
| Archives | ZIP containing any of the formats above |

Support for some audio formats, such as OGG, AIFF and M4A, depends on your browser. WAV is the safest choice.

There is no fixed time limit for sounds. Length is limited by memory: a compressed file such as MP3 can be under 64 MiB and still be too large once decoded. If that happens, shorten the file or lower its sample rate. A ZIP archive can be up to 256 MiB, both packed and unpacked.

**Long sounds:** a sound plays until the next note on the same track or the end of the bar. Continuous playback across several bars is not supported yet. Previews play up to 10 seconds.

#### Importing a pack

1. Download the pack from its original website.
2. Open Ljudbank (Sound Bank) and choose Importera effektpaket (Import effect packs), or drag the file to the import area.
3. Search for the sound, preview it and select the sounds you want to add.
4. Choose a track and bar and add the sound. Collapse or expand the layer to change its effects.

A sound pack usually contains instruments or samples, while an effect changes a sound that already exists. An XM pack can contain several instruments. Single waveforms often work best with single-cycle mode enabled.

Always check the licence in the original pack. AKWF has been released into the public domain by its creator. Other packs may have different terms, especially for redistribution in a game. Keep any attribution and licence text.

### Inspiration

Bitpop Studio grew out of an interest in older tracker programs such as ProTracker and FastTracker, where music is built row by row. BeepBox and Ableton's Learning Music are examples of educational ways to make music creation accessible.

The project's creator is developing their own non-commercial game and wanted a simple way to make original music for both cosy environments and boss fights. A personal source of inspiration is Syntax Error, the radio programme about video game music that aired on Sveriges Radio P3 (Swedish public radio). The programme began in 2000 and became a recurring weekly show in 2001. It showcased music from console and computer games.

#### A bit of trivia

Thomas "Sol" Sunhede created Syntax Error within the radio programme Frank. The first episode aired on 17 May 2000.

- [Syntax Error, the programme's own history](https://www.syntaxerror.nu/about.html)
- [Interview with Thomas Sunhede at Gamereactor (in Swedish)](https://www.gamereactor.se/syntax-error-i-spelens-tjanst-en-intervju-med-thomas-sunhede-1766293/)
- [BeepBox](https://www.beepbox.co/)
- [Ableton Learning Music](https://learningmusic.ableton.com/)

Bitpop Studio is an independent hobby project and is not affiliated with the programs, websites or radio programme mentioned.

### Licence

Bitpop Studio is released under the [MIT License](LICENSE). Bundled libraries and icons keep their own licences, listed in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Music you make with Bitpop Studio belongs to you. If you use sounds from external packs, the licences of those packs still apply.

## Svenska

En fristående musikeditor i en enda HTML-fil för att skapa chiptune och bitpop till egna spel. Editorn använder ett visuellt trackerrutnät där du placerar toner och trumslag, bygger takter och formar ljudet direkt i webbläsaren.

### Kom igång

1. Öppna [Bitpop Studio](https://jockegrege.github.io/bitpop-studio/) i en modern webbläsare. Adressen visar alltid den senaste versionen. Vill du köra utan internet laddar du ner `index.html` och öppnar den i webbläsaren.
2. Tryck på Spela och sänk vid behov volymen.
3. Klicka i rutnätet för att lägga till toner eller trumslag. Klicka på en ton igen för att gå uppåt i skalan, eller dra den uppåt eller nedåt för att ändra tonhöjd. Håll Skift medan du drar för att ändra en oktav i taget. Under uppspelning hör du ändringen direkt i musiken. På Mac håller du Cmd och drar för att kopiera en ton eller ett trumslag till en annan ruta, eller Ctrl och drar för att flytta. På andra datorer kopierar Ctrl och dra. Högerklicka för att ta bort.
4. Redigera spårens ljud och effekter för den valda takten. Lägg till externa ljud från Ljudbank om du vill.
5. Spara projektet som JSON för fortsatt redigering. Filnamnet får datum och tid, så att tidigare sparade filer finns kvar. Exportera ljudet när det är klart.

### Funktioner

- Fyra spår för melodi, bas, kick och virvel, med tempo, solo, mute och uppspelning.
- Arpeggio per ton: dur, moll, kvint, oktav, sus4, sept och dim. Håll Cmd + Option (Ctrl + Alt på andra datorer) och dra en ton uppåt eller nedåt.
- Tonsteg för klick och drag: halvton, moll-ters, dur-ters, kvint eller nästa ton i C-mollskalan.
- Flyttbara rutor: dra i handtaget överst på en ruta för att lossa den, och sätt tillbaka en eller alla med ett klick.
- Arrangera, namnge, kopiera, flytta och upprepa takter. Markera flera takter för att ändra deras ljud och effekter samtidigt.
- Plus- och minusknappar på alla reglage för ändringar ett steg i taget.
- Högerklicka på ett spårnamn för att kopiera alla dess toner och klistra in dem i en annan takt.
- Inbyggda vågformer, volym och tonlängd, eko, rumsklang, bitkross och mjukhet.
- Separata effekter per spår och takt samt effekter för hela låten.
- Stapla externa ljudlager med egna inställningar och aktivera eller avaktivera dem.
- Importera ljud och tracker-instrument från filer eller ZIP. Sök och välj vilka ljud som ska importeras.
- Tre färgteman och egna sparade färger.
- Projektfiler, lokalt autosparande och återställning. Spara även en projektfil som säkerhetskopia eftersom webbläsarens lagring kan rensas.
- Export till WAV, MP3 och XM. Använd WAV för spelmotorer som Godot och kontrollera loopskarven i spelet.
- Ångra (Cmd/Ctrl + Z) och gör om (Cmd/Ctrl + Y), samt bekräftelse före större destruktiva ändringar, till exempel att tömma en takt eller ersätta projektet.

### Ljudpaket och webbplatser

Effektpaketen finns på webbplatserna nedan. De ingår inte i det här repot; i det lokala projektet ligger de i mappen `Effektpaket/`, som ignoreras av Git. Ladda ner de paket du vill ha och samla dem gärna i en mapp med samma namn.

| Webbplats | Vad du hittar |
| --- | --- |
| [Adventure Kid](https://www.adventurekid.se/akrt/waveforms/adventure-kid-waveforms/) | AKWF, en stor samling korta enperiodiga vågformer för syntljud. Börja gärna med chip- eller oscillatorfilerna. |
| [AKWF på GitHub](https://github.com/KristofferKarlAxelEkstrand/AKWF-FREE) | Källarkiv för Adventure Kid Waveforms med licensinformation. |
| [MilkyTracker Downloads](https://milkytracker.org/downloads/) | Instrument och samplepaket för trackers, bland annat milkypack01 i XM-format. |
| [Free Wave Samples](https://freewavesamples.com/) | Inspelade instrument och syntar i WAV-format. Kontrollera användningsvillkoren för varje ljud. |

#### Format som kan importeras

| Typ | Format |
| --- | --- |
| Ljudfiler (högst 64 MiB per fil) | WAV (`.wav`, `.wave`), MP3, OGG, FLAC, AIFF (`.aif`, `.aiff`), M4A |
| Trackerinstrument och moduler | XI, XM, MOD |
| Arkiv | ZIP som innehåller något av formaten ovan |

Stödet för vissa ljudformat, till exempel OGG, AIFF och M4A, beror på webbläsaren. WAV är det säkraste valet.

Det finns ingen fast tidsgräns för ljud. Längden begränsas av minnet: en komprimerad fil, till exempel MP3, kan vara mindre än 64 MiB och ändå bli för stor när den avkodas. Korta i så fall filen eller sänk samplingsfrekvensen. Ett ZIP-arkiv får vara högst 256 MiB, både packat och uppackat.

**Långa ljud:** ett ljud spelas till nästa ton på samma spår eller till taktens slut. Sammanhängande uppspelning över flera takter stöds inte ännu. Provlyssning spelar upp till 10 sekunder.

#### Importera ett paket

1. Ladda ner paketet från dess ursprungliga webbplats.
2. Öppna Ljudbank och välj Importera effektpaket, eller dra filen till importområdet.
3. Sök efter ljudet, provlyssna och markera de ljud du vill lägga till.
4. Välj spår och takt och lägg till ljudet. Fäll ihop eller expandera lagret för att ändra dess effekter.

Ett ljudpaket innehåller ofta instrument eller samplingar, medan en effekt förändrar ett ljud som redan finns. Ett XM-paket kan innehålla flera instrument. Enstaka vågformer fungerar ofta bäst med enperiodsläget aktiverat.

Kontrollera alltid licensen i originalpaketet. AKWF har gjorts tillgängligt som public domain av skaparen. Andra paket kan ha andra villkor, särskilt för vidareutdelning i ett spel. Behåll eventuell attribution och licenstext.

### Inspiration

Bitpop Studio växte fram ur intresset för äldre trackerprogram som ProTracker och FastTracker, där musik byggs rad för rad. BeepBox och Abletons Learning Music är exempel på pedagogiska sätt att göra musikskapande lättillgängligt.

Projektets skapare utvecklar ett eget, icke-kommersiellt spel och ville ha ett enkelt sätt att göra egen musik till både mysiga miljöer och bossfighter. En personlig inspirationskälla är Syntax Error, radioprogrammet om spelmusik som sändes i Sveriges Radios P3. Programmet började 2000 och blev ett återkommande veckoprogram 2001. Det lyfte fram musik från tv- och datorspel.

#### Lite kuriosa

Thomas ”Sol” Sunhede skapade Syntax Error inom radioprogrammet Frank. Det första avsnittet sändes den 17 maj 2000.

- [Syntax Error, programmets egen historik](https://www.syntaxerror.nu/about.html)
- [Intervju med Thomas Sunhede hos Gamereactor](https://www.gamereactor.se/syntax-error-i-spelens-tjanst-en-intervju-med-thomas-sunhede-1766293/)
- [BeepBox](https://www.beepbox.co/)
- [Ableton Learning Music](https://learningmusic.ableton.com/)

Bitpop Studio är ett fristående hobbyprojekt och är inte anslutet till de nämnda programmen, webbplatserna eller radioprogrammet.

### Licens

Bitpop Studio är släppt under [MIT-licensen](LICENSE). Inbyggda bibliotek och ikoner har kvar sina egna licenser, som finns i [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

Musik som du skapar med Bitpop Studio tillhör dig. Om du använder ljud från externa paket gäller fortfarande paketens licenser.
