**Teny malagasy** · [English](README-en.md)

Safidio ny **Edit › Language › Malagasy** raha hanova ny fitenin’ny seha-pampiasa.
Dika andrana ny fandikan-teny; izay mbola tsy voadika dia miseho amin’ny teny anglisy.

<p align="center">
  <a href="https://getartcraft.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/brand/artcraft-logo-white.svg">
      <img alt="ArtCraft" src="docs/brand/artcraft-logo.svg" width="200">
    </picture>
  </a>
</p>


<p align="center">
  <img src="assets/app-icon/hicolor/256x256/apps/ai.storyteller.filmcraft.png" width="128" height="128" alt="FilmCraft kisary: vorondolo voasokitra amin'ny taila volomparasy">
</p>

<h1 align="center">FilmCraft</h1>

<p align="center">
  <b>Fanitsiana lahatsary, loko ary feo: rindrankajy fanamboarana lahatsary nosoratana manontolo tamin’ny Rust.</b>
</p>

<p align="center">
  Fitaovana loharano misokatra ho amin’ny fanitsiana lahatsary maoderina, tsy voafatotra amin’ny filaharan’ny fakana sary. Mandeha amin’ny macOS, Windows, Linux ary amin’ny tranonkala amin’ny alalan’ny WebAssembly.<br>
  Avy amin'ny ekipa ArtCraft.
</p>

<p align="center">
  <a href="#license-and-credits"><img alt="Fahazoan-dalana: MIT OR Apache-2.0" src="https://img.shields.io/badge/license-MIT%20%7C%20Apache--2.0-8b5cf6?style=flat-square"></a>
  <img alt="Voasoratra amin'ny Rust madio" src="https://img.shields.io/badge/pure-Rust-6a3fd6?style=flat-square&logo=rust&logoColor=white">
  <img alt="Miasa amin'ny macOS, Windows ary Linux" src="https://img.shields.io/badge/runs%20on-macOS%20%7C%20Windows%20%7C%20Linux-8b5cf6?style=flat-square">
  <a href="#status"><img alt="Toetra: tanora ary mihetsika haingana" src="https://img.shields.io/badge/status-young%20and%20moving%20fast-6a3fd6?style=flat-square"></a>
  <br>
  <a href="https://sonarcloud.io/project/overview?id=storytold_filmcraft"><img alt="Notarafina tamin'ny SonarCloud" src="https://img.shields.io/badge/Scanned_by-SonarCloud-4b9fd5?style=flat-square&logo=sonarqubecloud&logoColor=white"></a>
  <a href="https://coderabbit.ai"><img alt="Nodinihin'ny CodeRabbit" src="https://img.shields.io/coderabbit/prs/github/storytold/filmcraft?style=flat-square&label=Reviewed%20by%20CodeRabbit&logo=coderabbit"></a>
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Midira ao amin'ny vondrom-piarahamonina ArtCraft ao amin'ny Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<p align="center">
  <a href="https://getartcraft.com/apps/filmcraft"><b>FilmCraft amin'ny getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">Ireo singa mifandraika amin'ny Crafting Apps</a>
</p>

<br>

<p align="center">
  <img src="docs/images/filmcraft-hero.png" alt="FilmCraft ao amin'ny sehatry ny Color, eo afovoany amin'ny alàlan'ny fanadihadiana Apollo 11 avy amin'ny sarin'ny NASA: ny Program Monitor amin'ny Saturn V manadio ny tilikambo fanombohana miaraka amin'ny Launch Complex 39A ambany ambany ary ny dikanteny an-habakabaka, ny Effect Controls miaraka amin'ny fametahana loko sy ny Scale keyframes eo amin'ny tifitra, ny fametahana ny lokon'ny NASA, ny tontonana fandrefesana ny lokon'ny NASA. 49 fanapahana sary, B-roll, anaram-boninahitra, raki-peo, horonam-peo ho an'ny asa fitoriana, fandriana mozika miondrika, marika nomena anarana, fizarana nadika ary metatra fanamafisam-peo mivantana" width="100%">
</p>

<p align="center"><sub><i>Apollo 11 - Filaminana</i>: fanitsiana fanadihadiana naharitra telo minitra momba ny fandefasana sarimihetsika 1969 an'ny NASA, ny fipetrahana ary ny moonwalk, miaraka amin'ny dikanteny avy amin'ny transcript iraka. Ny sary tsirairay ao anatin'ireo pikantsary ireo dia avy amin'ny sarin'ny sehatra ho an'ny daholobe, voadika, natambatra ary naoty naoty araka ny kaody FilmCraft manokana.</sub></p>

> [!NOTE]
> **ArtCraft dia vondrom-piarahamonina mpanakanto avy amin'ny lafim-piainana rehetra.** Digital, generative, mozika,
> lalao — raha manao zavatra ianao dia iray aminay. **[Tongasoa eto amin'ny Discord](https://discord.gg/artcraft).**

<p align="center">
  <a href="#edit">Ahitsy</a> ·
  <a href="#color">Loko</a> ·
  <a href="#effects-and-motion">Vokatra hita maso</a> ·
  <a href="#audio">Feo</a> ·
  <a href="#titles-and-captions">Lohateny</a> ·
  <a href="#formats-and-codecs">Formats</a> ·
  <a href="#export">Aondràna</a> ·
  <a href="#interchange">Fifanakalozana</a> ·
  <a href="#built-for-agents">Agents</a> ·
  <a href="#get-started">Manomboha</a> ·
  <a href="#downloads">Fisintomana</a> ·
  <a href="#documentation">Docs</a> ·
  <a href="#status">Status</a>
</p>

<br>

FilmCraft dia tonian-dahatsoratra matihanina tsy an-tariby: tontonana mahazatra, toeram-piasana, fitaovana ary hitsin-dàlana, ka efa fantatry ny tananao hoe aiza ny zava-drehetra. Eo ambany dia vaovao avy amin'ny bitstream miakatra. Ny codecs H.264, HEVC, ProRes ary AAC dia antsika manokana, nosoratana tamin'ny Rust avy amin'ny famaritana ho an'ny daholobe. Ny compositor GPU dia miasa amin'ny hazavana tsipika. Ny matematika frame dia mandeha amin'ny ora integer marina, noho izany dia tsy mandeha mihitsy ny fanovana. Ary ny hetsika rehetra ao amin'ny fampiharana dia baiko ahafahan'ny mpiasan'ny AI mitondra fiara araka izay azonao atao.

<br>

<a name="edit"></a>

## Ahitsy

<p align="center">
  <img src="docs/images/filmcraft-assembly.png" alt="Toeram-piasan'ny fivoriambe: dabam-baravarankely misy sarimihetsika, Carnaval of Souls in the Source monitor, Night of the Living Dead cemetery nalaina tao amin'ny Monitor Program, ary ny tranofiara amin'ny fandaharam-potoana misy lalana telo misy isa Chopin amin'ny A2 sy metatra avo." width="100%">
</p>

<p align="center"><sub>Ny toeram-piasana Assembly, manapaka tranofiara ho an'ny <i>Alin'ny maty velona</i> (1968) miaraka amin'ny fampidirana avy amin'ny <i>Karnavalin'ny fanahy</i> (1962).</sub></p>

**Timeline efa fantatrao.** Loharano sy Programa mpanara-maso, daba misy thumbnails, fandaharam-potoana maromaro miaraka amin'ny bokotra patch sy kendrena, hidin'ny sync ary fifantenana mifandray. Eo daholo ny sehatra Fanovana, Assembly, Color, Effects ary Audio, ary ny tontonana rehetra dia mipetaka na aiza na aiza tianao.

- **Fanovana misy teboka telo.** Mariho ny In sy Out ao amin'ny Monitor Source, avy eo ampidiro (`,`) na overwrite (`.`) eo amin'ny lalana voapetaka. Atsangano (`;`) ary extract (`'`) miverena miverina.
- **Isaky ny trim.** Ripple, roll, slip, slide, rate stretch ary fitaovana hareza. Ny maodely Trim dia mifidy teboka fanitsiana ho toy ny ripple, roll na trim, manosika azy ireo amin'ny frame iray isaky ny mandeha (`⌥←` `⌥→`, ×5 miaraka amin'ny `⇧`), manova ny karazana trim amin'ny `⌃T` ary manitatra azy ireo amin'ny playhead miaraka `E`. `Q` Ary `W` amboarina amin'ny lohatenin'ny playhead, ary amin'ny toerana tsy misy na inona na inona afeno ny elanelana eo amin'io lafiny io. Ny **Trim Monitor** mampiseho ny lafiny roa amin'ny fanovana, ny **Slip Monitor** mampiseho ny sary manodidina ny slip rehefa taritinao (ny clip teo aloha, ny In sy Out vaovao, ny clip manaraka), ary **trimming mavitrika** trims mivantana rehefa milalao: `L` mandroso, `J` miverina, `K` mijanona sy manolo-tena toy ny dingana iray manafoana.
- **Ora marina.** Ny fanovana rehetra dia kajy amin'ny tsikombakomba integer: 254, 016, 000, 000 isan-tsegondra, izay mizara mitovy amin'ny tahan'ny rafitra mahazatra sy ny tahan'ny santionany. 23.976, 29.97 drop-frame ary 59.94 dia marina, fa tsy eo ho eo.
- **Miantehitra amin'ny antsipiriany ny pros.** Marka misy loko, anarana ary faharetana; fanondranana naoty famerenana amin'ny filaharan'ny **Fanamarihana ▸ Manondrana marika ho CSV…**; ampio fanitsiana (`⌘K`) amin'ny lalana iray na rehetra; akany; kopia, apetaho ary apetaho ny fampidirana; famafana sy hanidy hantsana; mikapoka; fanafoanana tsy misy fetra miaraka amin'ny tontonana History.
- **Ny fanalahidinao.** Tonian-dahatsoratra Shortcuts Keyboard (`⌥⌘K`) miaraka amin'ny fitendry voasintona, hitsin-dàlana manokana amin'ny tontonana, fampitandremana momba ny fifandirana ary preset ho an'ny FilmCraft sy ny fandrindrana fanalahidy NLE mahazatra.
- **Aza very asa mihitsy.** Ny Saves dia atomika, ny auto-save dia mitazona andiana dikan-teny mihodina, ary ny diary famerenam-pandrefesana nosoratana iray segondra taorian'ny fanovana tsirairay dia mamerina ny fiovana tsy voatahiry aorian'ny fianjerana na fahatapahan-jiro.

<p align="center">
  <img src="docs/images/filmcraft-timeline.png" alt="Fotoana akaiky akaiky: Night of the Living Dead tifitra misy levona amin'ny V1, Carnaval of Souls insert amin'ny V2, ny Chopin nocturne ho toy ny onjam-be maitso amin'ny A2, marika miloko eo amin'ny mpanapaka, ary ny mari-pamantarana avo lenta mamaky vetivety, fohy, mitambatra ary tena-peak." width="100%">
</p>

<p align="center"><sub>Manakaiky: levona, ampidiro ao amin'ny V2, ny isa amin'ny A2, marika miloko, ary ny haavon'ny feo eo ankavanana.</sub></p>

<br>

<a name="color"></a>

## Loko

<p align="center">
  <img src="docs/images/filmcraft-color.png" alt="Toerana fiasana miloko eo amin'ny Charade (1963): Cary Grant sy Audrey Hepburn ao amin'ny fanaraha-maso Program, ny onjam-peo sy ny vectorscope eo ankavia, ary ny kobam-pitaterana sy ny fandaharam-potoana etsy ambany" width="100%">
</p>

<p align="center"><sub>Mandeha ny sehatry ny asa Color <i>Charade</i> (1963), miaraka amin'ny sehatra mivantana eo anilan'ny Monitor Program.</sub></p>

**Tonta fanasokajiana loko feno**, araka ny filaharan'ny mpanao loko:

- **Fanitsiana fototra:** mari-pana sy loko, famirapiratana, mifanohitra, manasongadina, aloka, fotsy, mainty, saturation.
- **famoronana:** endrika valo naorina miaraka amin'ny fanaraha-maso ny hamafin'ny, miampy sarimihetsika manjavozavo, maranitra ary vibrance. Ny endrika dia fiovan'ny loko voasoratra amin'ny kaody fa tsy rakitra LUT.
- **Curves:** tonian-dahatsoratra curve RGB misy interpolation monotone-cubic (tsy misy overshoot), ary hue vs saturation, hue vs hue, hue vs luma, luma vs saturation ary saturation vs saturation.
- **Kodiarana loko:** kodiarana aloka, midtone ary manasongadina, samy manana ny fifehezany ny fahamaivanany.
- **HSL faharoa:** asio loko amin'ny loko, saturation ary luma, jereo ny lakile ho matte, ary izay nofidinao ihany no ahitsio.
- **Vignette:** habe, teboka afovoany, boribory ary volom-borona.

<table>
  <tr>
    <td width="34%" valign="top" align="center">
      <img src="docs/images/filmcraft-color-panel.png" alt="Ny tontonana fanasokajiana loko ao amin'ny Charade (1963): Fanitsiana fototra miaraka amin'ny mari-pana miloko sy ny loko, ny fizarana Creative sy Curves nirodana, ny aloka, ny midtone ary ny kodiarana misongadina, ary ny HSL Secondary sy Vignette."><br>
      <sub><b>Ny tontonana fanasokajiana loko.</b> Fanitsiana fototra, Kodiarana loko ary ny fizarana hafa rehetra, samy manana ny switch on/off azy manokana.</sub>
    </td>
    <td width="66%" valign="top" align="center">
      <img src="docs/images/filmcraft-scopes.png" alt="Ny sakan'ny horonan-tsary: onjam-peo luma maitso ary skopopika amin'ny frame Charade (1963)"><br>
      <sub><b>Saika milaza ny marina.</b> Ny onjam-peo sy ny vectorscope dia kajy avy amin'ny rafitra naoty. Ny fanasokajiana rehetra dia mitranga amin'ny hazavana tsipika, amin'ny mitsingevana 32-bit.</sub>
    </td>
  </tr>
</table>

<br>

<a name="effects-and-motion"></a>

## Vokatra sy fihetsika

<p align="center">
  <img src="docs/images/filmcraft-effects.png" alt="Toeram-piasana Effects: Fanaraha-maso ny vokatra miaraka amin'ny Motion, Opacity, Time Remapping ary naoty loko, ny NASA's Earth Views avy amin'ny ISS ao amin'ny Program Monitor, ary ny navigateur Effects misokatra amin'ny Dissolve transitions" width="100%">
</p>

<p align="center"><sub>ny NASA <i>Fijery tany avy amin'ny ISS</i> miaraka amin'ny fijery ampiharina, ary ny navigateur Effects misokatra amin'ny levona.</sub></p>

- **Biby Effects Video feno (mihoatra ny fiantraikan'ny 90 manerana ny sokajy 16), vokatry ny lova, miampy ny fifindrana 30.** Blurs (Bokeh, Focus, Compound), lakile (Ultra Key, Track Matte), fanodinkodinana (Corner Pin, Turbulent Displace, Warp Stabilizer), Jiro & Mamirapiratra, Vidéo Immersive (VR) amin'ny horonan-tsary mitovy, Posterize Time, Echo sy ny maro hafa. Atsaharo ny lakroa, atsoboka amin'ny mainty na fotsy, levona ny sarimihetsika, ny famafana, ny irises, ny fanosehana, ny slides, ny zooms, ny peel peel, ny cube spines ary ny maro hafa.
- **Motion sy opacity isaky ny clip:** toerana, mizana, fihodinana, teboka vatofantsika ary anti-flicker, miampy ny maodely mifangaro 26.
- **Famoronana keyframing mandroso:** linear, Bezier, Auto and Continuous Bezier, mihazona, manamora ny miditra sy miala. Ny Effect Controls dia mampiseho lalan'ny keyframe ho an'ny mari-pamantarana tsirairay eo ambanin'ny fehezin'ny fotoana miaraka amin'ny tahony playhead, ary ny mari-pamantarana mihetsika tsirairay dia misokatra amin'ny **ny sanda sy ny vitesse grafika** miaraka amin'ny fitantanam-pitondrana azo taritina. Effect Controls sy ny Properties tontonana mizara ny keyframe navigator (◀ ◆ ▶): ampio na esory ny keyframe eo amin'ny playhead, mandehana mankany amin'ny teo aloha na manaraka.
- **Mpamorona GPU** naorina tamin'ny wgpu (Metal, Vulkan, DirectX 12, WebGPU). Izy io dia maka YUV mivantana avy amin'ny decoder miaraka amin'ny supersampling dian-tongotra ary mifangaro amin'ny hazavana tsipika. Ny lalan'ny CPU dia manome frame mitovy, ary ny roa dia mifanatrika.

<p align="center">
  <img src="docs/images/filmcraft-keyframes.png" alt="Fanaraha-maso ny vokatra miaraka amin'ny sarin'ny sanda sy ny hafainganam-pandeha amin'ny fanerena Scale mora kokoa amin'ny karatra anaram-boninahitra Night of the Living Dead, ny fanaraha-maso Programa mampiseho ny lohateny amin'ny lalana iray, ary ny tontonana Properties misy Transform and Crop" width="100%">
</p>

<p align="center"><sub>Fampidirana mora amin'ny karatry ny lohateny: ny sarin'ny sanda, ny sarin'ny hafainganam-pandeha ary ny fitaovan'ny influence Bezier.</sub></p>

<br>

<a name="audio"></a>

## Feo

- **Metera fanamafisam-peo mifanaraka amin'ny fenitra fampielezam-peo.** Fanamafisana vetivety, fohy ary mitambatra ary tena tampon'ny ITU-R BS.1770 sy EBU R128, miaraka amin'ireo metatra ambony. Mifanaraka amin'ny ffmpeg's ny famakiana natambatray `ebur128` sivana hatramin'ny ampahafolon'ny LU.
- **Clip vokatry ny tranomboky DSP manokana:** parametric EQ, sivana avo lenta, fandalovana ambany ary fandalovan'ny bandy, dinamika, famerana tena-peak, fanemorana, reverb, DeNoise, DeHummer, invert ary fifindran'ny pitch. Ny paramètre dia azo amboarina. Mitohy hatrany ny vokatra mandritra ny fikosoham-bary, playback ary fanondranana, miaraka amin'ny fanonerana ny fahatarana.
- **Mixer Track Audio sy Mixer Clip Audio:** faders, pan, mute, solo, slot insert dimy isaky ny track (pre- na post-fader), mandefa, submix ary track Mix, ny santionany-marina sy ny latency-compensated. 24 dia misy fiantraikany telo isaky ny mifangaro eo amin'ny enina heny haingana kokoa noho ny tena izy amin'ny fotony iray.
- **Automation toy ny console:** Mamaky, Mametaka, Mikasika ary Manorata maodely voarakitra mivantana avy amin'ny mixer mandritra ny playback, aseho sy ovaina ho toy ny frame keyframes amin'ny timeline. Miampy ny fifanakalozan-dresaka Audio Gain (mametraka, manitsy, manara-penitra) ary tsy mitsaha-mitombo hery.
- **Famerenana ny famantaranandro audio.** Ny karatra fanamafisam-peo no famantaranandro lehibe, ka ny sary dia manaraka ny feo ary tsy ny mifanohitra amin'izany mihitsy.

<br>

<a name="titles-and-captions"></a>

## Lohateny sy soratra fanazavana amin’ny lahatsary

- **Motera lahatsoratra tena izy:** OpenType mamolavola miaraka amin'ny kerning sy ligatures, lahatsoratra bidirectional, fanapahana tsipika, fanaraha-maso ary fitarihana, voasintona amin'ny hazavana tsipika sy maranitra amin'ny ambaratonga na fihodinana rehetra.
- **Fitaovana karazana, endrika ary pen** eo amin'ny Program Monitor: tsindrio raha te-hitendry, manitsy miaraka amin'ny caret sy ny fifantenana, hisintona mahitsizoro, ellipses ary lalana. Ny clips grafika dia mitahiry sosona lahatsoratra sy endrika misy famenoana, tsipika, lamosina ary aloka, azo ovaina daholo ary ovaina ao amin'ny tontonana Properties.
- **Soso-kevitra:** lohateny amin'ny endrika Subtitle, CEA-608, CEA-708 ary Teletext; manafatra sy manondrana SRT, WebVTT ary SCC miaraka amin'ny fotoana voafaritra tsara; amboary ny lohateny ao amin'ny tontonana Text ary dory ho aondrana.
<br>

<a name="formats-and-codecs"></a>

## Format sy codec

Tsy misy FFmpeg ao anatiny. Ny codecs video, AAC, Opus ary ny kaontenera dia ny kaody Rust antsika manokana, nampiharina tamin'ny ITU-T, ISO ary IETF ho an'ny daholobe ary nosedraina tamin'ny frame amin'ny ffmpeg ho oracle ivelany.

| | Decode | Encode | Fanamarihana |
|---|:---:|:---:|---|
| **H.264 / AVC** | ✓ | ✓ | Decoder bit-marina amin'ny stream 37+, 500–600 fps amin'ny 1080p. Encoder: profil ambony, Main sy Baseline, CABAC, B-frames, CRF/CBR/VBR/2-pass |
| **HEVC / H.265** | ✓ | | Main sy Main 10, bit-marina amin'ny 41 streams (taila, WPP, PCM, references maharitra), momba ny 225 fps amin'ny 1080p |
| **Apple ProRes** | ✓ | ✓ | Mamadika 422 Proxy ho 4444 XQ; fanondranana manoratra 422 HQ |
| **AAC-LC** | ✓ | ✓ | |
| **VP8** | ✓ | | Ny fitaovana famandrihana rehetra, dikan-teny bitstream 0–3, sary alterf miafina, sosona alpha amin'ny WebM mangarahara; bit-exact miaraka amin'ny libvpx amin'ny vectors fitsapana VP8 navoakany; amin'ny WebM/Matroska sy MP4 |
| **VP9** | ✓ | | Profiles 0–3, 8/10/12-bit, 4:2:0 to 4:4:4, tiles and superframes; bit-exact on 50+ streams; in WebM/Matroska and MP4 |
| **Opus** | ✓ | | SILK, CELT, hybrid ary multistream manodidina; isan-karazany-marina amin'ny zezika mifanaraka amin'ny RFC 8251; amin'ny WebM/Matroska sy MP4 |
| **AV1** | ✓ | | Profile lehibe, 8/10-bit 4: 2: 0 ary monochrome, ny fitaovana fanodinana rehetra misy. voamaina sarimihetsika, superres sy sosona habakabaka; bit-exact miaraka amin'ny libdav1d amin'ny vectors libaom voasedra; amin'ny MP4 sy WebM/Matroska |
| **DNxHD / DNxHR** | ✓ | ✓ | SMPTE ST 2019-1 CIDs (LB mankany 444, 8 / 10 / 12-bit); fanondranana manoratra DNxHR amin'ny MOV |
| **MJPEG, PCM** | ✓ | ✓ | |
| **MP3, FLAC, ALAC, Vorbis** | ✓ | | Via ny [symphonia](https://github.com/pdeljanov/Symphonia) crate (MPL-2.0) amin'izao fotoana izao, hosoloina ny anay |
| **MP4 / MOV** | ✓ | ✓ | MP4 fragmented, lisitry ny fanovana, tracks timecode |
| **Matroska / WebM** | ✓ | | Lacing, Cues, fanalana lohapejy, metadata loko HDR |
| **AVI** | ✓ | | AVI 1.0 sy OpenDML (rakitra lasa 1 GB); Motion JPEG, H.264, HEVC ary RGB / YUV tsy voatsindry miaraka amin'ny PCM, MP3, MP2 na AC-3. DivX / Xvid sy DV mbola tsy |
| **Stills** | ✓ | ✓ | Manafatra PNG, JPEG, GIF, WebP, TIFF ary BMP (GIF, APNG ary WebP ho clip, misy mangarahara); manondrana andalana PNG sy GIF mihetsika |

Also imported: MPEG-2 / MPEG-1 video, AC-3, MP2, MXF (OP1a / OP-Atom), MPEG transport and program streams (AVCHD, broadcast, DVD), Ogg and image sequences. Not yet: camera RAW, E-AC-3. Hardware decoding works on macOS (VideoToolbox), Windows (Media Foundation) and Linux (VA-API for H.264, HEVC, VP8, VP9 and AV1; NVDEC for H.264, HEVC and VP8); H.264 export can use NVIDIA's encoder on Windows and Linux (opt-in), and H.265 (HEVC Main, 8-bit) export works through it (NVENC on Windows and Linux, VideoToolbox on macOS). AV1 export uses NVIDIA NVENC on Windows only (Main 8-bit and Main 10 HDR) ([#30](https://github.com/storytold/filmcraft/issues/30)).

<br>

<a name="export"></a>

## Aondràna

<p align="center">
  <img src="docs/images/filmcraft-export.png" alt="Fomba fanondranana: toerana ho an'ny Media File, YouTube, Vimeo, TikTok, Instagram ary FTP eo ankavia, sary Alin'ny Maty Velona ao amin'ny preview, ary H.264 eo ankavanana (1440x1080 amin'ny 23.976 fps, 48000 Hz stereo, filaharana manontolo)" width="100%">
</p>

<p align="center"><sub>Fomba fanondranana, napetraka hanoratra ny tranofiara ho H.264 MP4.</sub></p>

- **H.264 MP4 amin'ny AAC, mampiasa ny encoders manokana.** 6-segondra 960×540 dia maka 1.3 segondra ary mamadika ao amin'ny ffmpeg tsy misy fampitandremana iray, miaraka amin'ny fijerena lesoka henjana.
- **koa:** Apple ProRes 422 HQ sy Motion JPEG ao amin'ny QuickTime, MXF OP1a ary OP-Atom mahazatra (DNxHR, ProRes na H.264 miaraka amin'ny PCM ary atombohy ny timecode), filaharana PNG, GIF animé ary WAV.
- **Asa fototra** miaraka amin'ny fandrosoana sy fanafoanana, noho izany dia manohy manitsy ianao mandritra ny famoahana azy.
- **Fampisehoana mialoha:** ny bar dia manamarika fizarana maitso, mavo na mena; voatahiry amin'ny votoaty ny preview navoaka, ka ny fanovana dia manafoana ny zavatra mikasika azy ary mamerina ny maitso.

<br>

<a name="interchange"></a>

## Fifanakalozana

Afindrao ny fandaharam-potoana eo anelanelan'ny FilmCraft sy ny mpamoaka lahatsoratra hafa rehetra:

- **FCP 7 XML (xmeml):** endrika fifanakalozam-potoana manara-penitra indostrialy. Izy io dia mitondra filaharana, fifindrana, mpamokatra, Motion, Opacity, Time Remap ary haavo feo, miaraka amin'ny keyframes.
- **FCPXML 1.9–1.11:** ny hazondamosiko, clips mifandray toy ny lalana, tetezamita, retiming sy fitambarana clips.
- **OpenTimelineIO:** ny endrika fifanakalozam-baovao misokatra amin'ny indostrian'ny sarimihetsika, mihodinkodina isaky ny FilmCraft amin'ny antsipiriany `metadata.filmcraft`.
- **CMX 3600 EDL:** ny endrika tranainy indrindra mbola ampiasaina, miaraka amin'ny code time-frame, levona, famafana, fiovana haingana (`M2`) ary EDL iray isaky ny hira.
- **AAF (Edit Protocol):** fandaharam-potoana mahazatra sy endrika fifanakalozam-peo. Horonantsary sy horonam-peo, levona sy mitsoka, habetsan'ny clip miaraka amin'ny keyframes, marika ary code time source; audio tafiditra na toy ny rakitra WAV / AIFF misaraka, voaravaka amin'ny tahony, misy fiantraikany amin'ny clip nadika sy tapaka ho mono, miampy fifangaroan-dahatsary azo atao. Ampidiro indray ny AAF, maka ny feo tafiditra.
- **OMF 2.0:** ny fanamafisam-peo: ny rindran-peo misy crossfades sy tombony, santionany-marina, miaraka amin'ny feo voarakotra na miaraka.

Import dia manambatra ny doka, ny haino aman-jery ary ny filaharana ao amin'ny tetikasanao ho toy ny dingana iray tsy azo atao, ary mampifandray ny rakitra media tsirairay hitany amin'ny kapila.

<br>

<a name="built-for-agents"></a>

## Namboarina hampiasain’ny mpiasa IA

Ny singa rehetra amin'ny sakafo, ny bokotra, ny slider ary ny fisintonana ao amin'ny FilmCraft dia a **baiko** miaraka amin'ny id, masontsivana voatendry ary fanjakana afaka. Misy mihoatra ny 650 baiko motera (`filmcraft-cli commands` mitanisa azy ireo), miaraka amin'ny baiko fanampiny fanampiny fanampiny. Ny UI, ny CLI, ny fantsona fanaraha-maso JSON ary ny **MCP mpizara** samy mandefa baiko iray ihany, ka i Claude na ny mpiasa rehetra dia afaka manapaka, manapaka, manasokajy, mampifangaro ary manondrana araka ny fomba ataon'ny olona iray. Ny UI dia azo entina amin'ny haavon'ny totozy sy ny fitendry ihany koa: manana id automatique ny widget tsirairay, ary afaka manindry, misintona, manoratra ary maka pikantsary ny mpiasa.

```jsonc
// over the control channel (JSON lines on TCP) or as MCP tool calls
{"method": "engine.execute", "params": {"command": "timeline.place",
  "params": {"item": 1, "track": "V1", "seconds": 0, "sourceIn": 284298240000000, "duration": 1270080000000}}}
{"method": "engine.execute", "params": {"command": "effects.setParam",
  "params": {"clip": 87, "effect": "lumetri", "param": "curve_luma", "value": [[0,0],[0.25,0.21],[0.75,0.82],[1,1]]}}}
{"method": "ui.screenshot", "params": {"path": "frame.png"}}
```

Ny tranofiara sy ny naoty amin'ireo pikantsary ireo dia naorina tamin'ny fomba mitovy, nataon'ny mpandraharaha iray mitondra ny fampiharana mihazakazaka.

<br>

<a name="everywhere"></a>

## Eny rehetra eny

- **teratany** amin'ny macOS, Windows ary Linux, miaraka amin'ny bara sakafo macOS teratany.
- **Ny tranonkala:** ny motera mitovy sy UI mandeha amin'ny navigateur amin'ny WebAssembly (`apps/filmcraft-web`, jereo [docs/web.md](docs/web.md)); isaky ny famoahana dia mandefa azy toy ny `filmcraft-web-<version>.zip`.
- **Ireo singa mifandraika amin'ny UI** Ny interface dia boaty iray (`ui-egui`) eo ambonin'ny motera, noho izany dia afaka manolo azy ny faran'ny anoloana hafa tsy mikasika ny lojika fanitsiana.

<br>

<a name="get-started"></a>

## Manomboha

Vaovao amin'ny fanovana amin'ny FilmCraft? Araho [Fanombohana: levona ny horonan-tsary sy ny keyframes amin'ny feo](docs/getting-started-fades.md).

```sh
cargo run --release -p filmcraft                           # the desktop app (--demo for the demo project)
cargo run --release -p filmcraft -- --control 9886         # plus the JSON-lines control server
cargo run --release -p filmcraft-cli -- commands           # list every engine command
cargo run --release -p filmcraft-cli -- mcp --headless     # MCP server without a window
```

Manolotra ihany koa ny fananganana teratany **繁體中文（台灣） (Shinoa nentim-paharazana, Taiwan)** ambany **Ahitsio > Fiteny** Na **Settings> General> Interface Language**. Ny safidy dia voatahiry amin'ny fandefasana manaraka ary afaka manaraka ny toerana misy anao. Ilaina ny endritsoratra amboarina na napetraka.

Avy amin'ny lahatsoratra japoney amin'ny interface sy amin'ny lohateny [craft-fonts](https://github.com/storytold/craft-fonts), fampidirana fananganana azo atao (mampiditra azy foana ny fananganana famotsorana; raha tsy misy izany FilmCraft dia mampiasa ny azy sy ny endri-tsoratra an'ny rafitra):

```sh
git clone https://github.com/storytold/craft-fonts ../craft-fonts
CRAFT_FONTS_DIR="$PWD/../craft-fonts" cargo run --release -p filmcraft
```

Raha te hampifandray mpiasa iray, apetraho ny CLI miaraka amin'ny `cargo install --path apps/filmcraft-cli --locked` avy amin'ny fakan'ny checkout ary misoratra anarana `filmcraft-cli mcp` miaraka amin'ny mpanjifanao MCP amin'ny alàlan'ny làlany tanteraka: tsotra `mcp` mitondra ny varavarankely misokatra raha vao mandeha ny mpiasa ao amin'ny FilmCraft (Settings › AI Integrations › Avelao ny mpiasan'ny AI hampiasa ity varavarankely ity), `mcp --headless` miasa tsy misy iray (ary mbola tsy voafetra amin'ny lahatahiry). Fametrahana ho an'ny roa: [docs/agents.md](docs/agents.md#setting-up-an-mcp-client). Ny protocole fanaraha-maso dia voarakitra ao [docs/control-protocol.md](docs/control-protocol.md). Nihitsoka, sa te hampiseho izay nataonao? Anontanio ao [Discord](https://discord.gg/artcraft).

<a name="documentation"></a>

## Antontan-kevitra

| | |
|---|---|
| [CONTRIBUTING.md](CONTRIBUTING.md) · [docs/contributing.md](docs/contributing.md) | Fametrahana, vavahady kalitao, fifanarahana fifanarahana, fomba hanampiana baiko, vokatra, codec, tontonana ary fananana |
| [AGENTS.md](AGENTS.md) | Ny fitsipika tsy maintsy arahin'ny mpandray anjara tsirairay: fananana, efitrano madio, fahazoan-dàlana |
| [docs/architecture.md](docs/architecture.md) | Layers, modely angon-drakitra, tobin'ny fotoana, rafitra baiko, fandefasana ary fanondranana fantsona |
| [docs/testing.md](docs/testing.md) | Fitsapana unit, fananana ary ffmpeg-oracle, fepetra marina, mari-pamantarana |
| [docs/agents.md](docs/agents.md) | mitondra fiara FilmCraft mihoatra ny MCP sy ny fantsona fanaraha-maso; ny fomba fampivoarana azy |
| [docs/control-protocol.md](docs/control-protocol.md) | Fanaraha-maso-fantsona sy MCP reference |
| [Torolàlana momba ny script](docs/lined-script.md) | Manafatra lahatsoratra an-tsary, alamino ny fandraisana, asio marika ny fifanakalozan-kevitra ary ampitahao ny vakiteny |
| [docs/project-files.md](docs/project-files.md) | `.fcproj` endrika, fifindra-monina schema, fitehirizana ho azy ary fanarenana ny fianjerana |
| [docs/graphics.md](docs/graphics.md) · [docs/captions.md](docs/captions.md) | Motera lahatsoratra, clips ary fitaovana; raki-peo sy endrika |
| [ROADMAP.md](ROADMAP.md) | Dingana, isa isa, fiteny, inona ny manaraka ary ny diarin'ny fandrosoana |
| [docs/target-app-parity.md](docs/target-app-parity.md) · [docs/gaps.md](docs/gaps.md) · [docs/roadmap.md](docs/roadmap.md) | Ny fanombanana ny fitoviana, ny lisitry ny tsy fahampiana, ny zava-bita ary ny fifantohana amin'izao fotoana izao |
| [docs/codec-parity.md](docs/codec-parity.md) · [docs/file-format-parity.md](docs/file-format-parity.md) · [docs/hardware-parity.md](docs/hardware-parity.md) · [docs/ui-parity.md](docs/ui-parity.md) · [docs/localization-parity.md](docs/localization-parity.md) | Lisitry ny fanamarinana mifanaraka amin'ny refy |

<a name="status"></a>

## Toetry ny tetikasa

FilmCraft dia tanora ary mihetsika haingana. Fanitsiana, trimming, multicam, loko, keyframes, effet, titles, captions, mixing, codecs ary asa fanondranana ankehitriny.

Ny FilmCraft dia ao amin'ny **alfa**. Manaraka laharana roa izahay ([docs/target-app-parity.md](docs/target-app-parity.md), averina refesina 2026-10-10):

- **Sakan'ny endri-javatra: ~86%.** Ireo singa amin'ny menio NLE matihanina, vokatra, fifindrana, tontonana ary endrika misy ao amin'ny FilmCraft (menu 92% sy vokatra 100% refesina).
- **Vonona amin'ny asa tena izy: ~56%.** Ny tombantombanay marina momba ny halehiben'ny FilmCraft dia ny fitantanana ny asa famokarana feno amin'ny tetikasa tena izy.

Ny banga lehibe indrindra amin'izao fotoana izao:

- **Hafainganam-pandeha amin'ny sary lehibe.** Hardware decoding works on macOS and Windows, and for H.264, HEVC, VP8, VP9 and AV1 on Linux (VA-API; NVDEC with NVIDIA's driver takes H.264, HEVC and VP8). Blend modes and the most common effects run on the GPU, but color grading, keys and export rendering still run on the CPU; H.264 encoding can use the hardware encoder on macOS, on Windows with an NVIDIA, AMD or Intel GPU and on Linux with an NVIDIA GPU (opt-in, Export ▸ Hardware encoding), and H.265 export is hardware-only (HDR sequences export Main 10 PQ / HLG with NVENC, AMD AMF or Intel Quick Sync where the GPU supports it; VideoToolbox writes 8-bit SDR) ([#30](https://github.com/storytold/filmcraft/issues/30)).
- **teratany `.prproj` fanafarana tetikasa.** `.prproj` mbola tsy afaka misokatra ny rakitra; mitondra filaharana ho FCP7 XML, AAF na OTIO.
- **Tsy misy plugins.** Tsy misy VST3 / Audio Units na OpenFX fampiantranoana.
- **Codec fanaterana.** H.264 is our only software delivery-codec export; H.265 exports only through a hardware encoder (NVIDIA, AMD or Intel on Windows: Main 8-bit SDR and, where the GPU supports it, Main 10 HDR PQ / HLG; VideoToolbox on macOS: 8-bit Main, SDR). AV1 export uses NVIDIA NVENC or Intel Quick Sync on Windows only (Main 8-bit and Main 10 HDR).
- **Fampahalalam-baovao sy sehatra tena izy.** Ny decoder anay dia somary marina amin'ny renirano mifanaraka, fa ny fakan-tsary sy ny rakitra an-telefaona any an'ala dia tsy voasedra. Windows sy Linux dia mahazo fitsapana kely kokoa noho ny macOS.
- **AI endri-javatra.** Vitsy hatreto; ny kabary amin'ny lahatsoratra dia tsy voatery ary tsy mandeha amin'ny laoniny.

Ny tatitra momba ny bug misy sary tena izy no zavatra mahasoa indrindra azonao alefa aminay: [manokatra olana](https://github.com/storytold/filmcraft/issues) na lazao aminay [Discord](https://discord.gg/artcraft).

<a name="architecture"></a>

## Rafitra

Efitra fiasana entana misy sosona:

| sosona | Crates |
|---|---|
| Codecs sy containers | `h264`, `hevc`, `vp9`, `prores`, `aac`, `opus`, `isobmff`, `matroska`, `avi`, `bitstream` |
| fototra | `time`, `geom`, `color`, `frame`, `media`, `text`, `project`, `audio-dsp` |
| Fanovana sy fifanakalozana | `edit`, `codecs`, `captions`, `format` (rakitra tetikasa), `interchange` |
| Rendering sy output | `render`, `gpu`, `export` |
| maotera | `engine`: fisoratana anarana baiko, fivoriana, fanalana, asa |
| Eo anoloana mifarana | `ui-egui`, `automation` (MCP), `apps/filmcraft`, `apps/filmcraft-cli` |
| Fanohanana fitsapana | `testkit` (ffmpeg oracles, fixtures), `golden` (fitsapana sary volamena) |

Tsy misy na inona na inona eo ambanin'ny faran'ny anoloana miankina amin'ny fitaovana UI na OS API. `cargo xtask ci` manamarina ny format, lints, fitsapana, ny fitsipika layering, ny fananana fananana ary ny fananganana wasm.

<a name="downloads"></a>

## Fisintomana

**Vaovao amin'ny FilmCraft?** Download izany avy amin'ny [Pejy FilmCraft ao amin'ny getartcraft.com](https://getartcraft.com/apps/filmcraft). Izany no fomba mora indrindra hametrahana azy.

**Te hamorona na endrika manokana?** Ny GitHub, ny [Kinova farany](https://github.com/storytold/filmcraft/releases/latest) manana ny fananganana rehetra voatanisa etsy ambany, ary [Kinova rehetra](https://github.com/storytold/filmcraft/releases) manana dikan-teny teo aloha sy ny fanamarihany. `<ver>` ao amin'ny anaran'ny rakitra no misy ny laharan'ny dikan-teny, ary `SHA256SUMS.txt` mitanisa checksum ho an'ny rakitra tsirairay.

**miaraka amin’ny [Homebrew](https://brew.sh)** amin'ny macOS na Linux, izay mitazona azy ireo amin'izao fotoana izao `brew upgrade`:

```sh
brew install --cask filmcraft    # the app
brew install filmcraft-cli       # the command-line tool
```

### Windows

| Kinova | Fampidirana | Azo alefa tsy mila fampidirana |
|---|---|---|
| x64 (64-bit Intel/AMD) | `filmcraft-<ver>-windows-x64.msi` | `filmcraft-<ver>-windows-x64-portable.zip` |
| arm64 (Snapdragon sy PC ARM hafa) | `filmcraft-<ver>-windows-arm64.msi` | `filmcraft-<ver>-windows-arm64-portable.zip` |
| x86 (32-bit) | `filmcraft-<ver>-windows-x86.msi` | `filmcraft-<ver>-windows-x86-portable.zip` |

Ny installers sy ny executables dia voasonia code.

**Raha tsy misokatra amin'ny Windows ny fampiharana:** Vulkan sy DirectX 12 ihany no manomboka ny fampiharana desktop
default, fa tsy OpenGL. Ny famelana ny wgpu hamorona ohatra OpenGL dia mety hianjera amin'ny mpamily grafika sasany (AMD's
`atio6axx.dll`) alohan'ny hisehoan'ny varavarankely, ka ny fampiharana dia hitsidihana ao amin'ny Task Manager ary hiala.
`WGPU_BACKEND` manafoana ny default ho an'ny famahana olana (ohatra `dx12` Na `vulkan`). In
PowerShell, avy amin'ny lahatahiry misy ny executable:

```powershell
$env:WGPU_BACKEND = "vulkan"
& .\filmcraft.exe
Remove-Item Env:WGPU_BACKEND                     # restore the default for later launches
```

Ny mazava `gl` Ny override dia mety hamerina ny fianjeran'ny mpamily amin'ny rafitra voakasika. Ampahany macOS, Linux
ary tsy miova ny default backend web.

PC izay nametrahana ny GPU avy amin'ny fonosana mpamily isan-karazany amin'ny mpivarotra iray (solosaina misy solosaina
Integrated sy AMD GPU discrete, ohatra) dia afaka mitanisa GPU iray indroa, indray mandeha isaky ny napetraka
dikan-tenin'ny mpamily Vulkan, ary ny varavarankely iray navoaka tamin'ny alàlan'ny iray maty dia nianjera tao anatin'ny mpamily
(`amdvlk64.dll`, kaody fivoahana `0xc0000005`). FilmCraft dia manao sary miaraka amin'ny vaovao ary milaza izany ao
`%APPDATA%\FilmCraft\Logs\filmcraft.log`; fametrahana fonosana mpamily iray isaky ny GPU dia manala ny
duplicate. Miaraka amin'ny mpamily iray isaky ny GPU ny adapter dia ny wgpu no fidiny, toy ny teo aloha.

### macOS

Mifidiana `aarch64` ho an'ny Apple silicone na `x86_64` ho an'ny Intel na aiza na aiza ampiasain'ny anaran-drakitra `<arch>`. Ny `universal` Ny fampidinana dia mandeha amin'ny Mac.

| Kinova | Rakitra | Fanamarihana |
|---|---|---|
| App, Apple silicone na Intel | `filmcraft-<ver>-macos-<arch>.dmg` | Voasonia sy notary |
| Fitaovana baiko, Apple silicon na Intel | `filmcraft-cli-<ver>-macos-<arch>.zip` | Voasonia sy notary |

### Linux

| Endrika | x86_64 | aarch64 (ARM64) | Fanamarihana |
|---|---|---|---|
| AppImage | `filmcraft-<ver>-linux-x86_64.AppImage` | `filmcraft-<ver>-linux-aarch64.AppImage` | Mihazakazaka na aiza na aiza; fanavaozana ny tenany amin'ny [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) (`.zsync` rakitra) |
| Flatpak | `filmcraft-<ver>-linux-x86_64.flatpak` | `filmcraft-<ver>-linux-aarch64.flatpak` | Sandboxed; `flatpak install --user <file>` |
| Debian/Ubuntu | `filmcraft-<ver>-linux-x86_64.deb` | `filmcraft-<ver>-linux-aarch64.deb` | |
| Fedora/RHEL/openSUSE | `filmcraft-<ver>-linux-x86_64.rpm` | `filmcraft-<ver>-linux-aarch64.rpm` | |
| Tarball | `filmcraft-<ver>-linux-x86_64.tar.gz` | `filmcraft-<ver>-linux-aarch64.tar.gz` | Esory ny entana ary mihazakazaka `./install.sh` |

RISC-V (riscv64): `filmcraft-<ver>-linux-riscv64.tar.gz` (tarball ihany; mila glibc 2.39+, oh. Ubuntu 24.04
na Debian 13).

Ny installer tarball dia mametraka ny FilmCraft, ny fitaovan'ny baikon'ny baiko sy ny fampidirana desktop
`~/.local`, tsy nahazo alalana avy amin'ny mpitantana. Ho an'ny mpampiasa rehetra, mihazakazaka
`sudo ./install.sh --prefix /usr/local` kosa. Ny fampandehanana ny installer indray dia manavao ny fametrahana.

**Gentoo (kojakojana ny fiarahamonina):** ny [:: snakebyte overlay](https://github.com/switch87/snakebyte-overlay)
Ireo singa mifandraika amin'ny Linux `media-video/filmcraft-bin`. Ny fiaraha-monina no mitantana azy fa tsy ny an'ny
FilmCraft ekipa, koa mitatitra ny olana fonosana amin'ny overlay:

```sh
eselect repository add snakebyte git https://github.com/switch87/snakebyte-overlay.git
emaint sync -r snakebyte
echo 'media-video/filmcraft-bin ~amd64' >> /etc/portage/package.accept_keywords/filmcraft
emerge --ask media-video/filmcraft-bin
```

### FreeBSD

Mitaky FreeBSD 15.1 na aoriana ny fampidinana FreeBSD voaorina mialoha; Tsy mifanaraka amin'ny FreeBSD 14.x.

| Kinova | Rakitra |
|---|---|
| x86_64 | `filmcraft-<ver>-freebsd-x86_64.tar.gz` |

<a name="web-webassembly"></a>

### Tranonkala (WebAssembly)

| Kinova | Rakitra | Fanamarihana |
|---|---|---|
| Site static | `filmcraft-web-<ver>.zip` | Mihazakazaka amin'ny navigateur maoderina; mampiantrano azy amin'ny mpizara static rehetra |

<a name="the-crafting-apps"></a>

## Ny fianakaviana Crafting Apps

Ny FilmCraft dia iray amin'ireo **Crafting Apps**: fitaovana famoronana maimaimpoana maimaim-poana avy amin'ny
[ArtCraft](https://getartcraft.com/) ekipa, samy nosoratana avy amin'ny scratch amin'ny Rust ary samy afaka
mijoro ho azy.

| | App | Inona no anton'izany | Kaody | Fanazavana |
|:-:|---|---|---|---|
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | Fanovana sary: sosona, saron-tava, karazana ary rakitra PSD tena izy | [GitHub](https://github.com/storytold/photocraft) | [Tranonkala](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | Vector fanoharana | [GitHub](https://github.com/storytold/vectorcraft) | [Tranonkala](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | Fanovana horonan-tsary, loko ary feo | [GitHub](https://github.com/storytold/filmcraft) | [Tranonkala](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Tranomboky sary sy fampandrosoana manta | [GitHub](https://github.com/storytold/lightcraft) | [Tranonkala](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | Mamaky, mandamina ary miaro ny PDF | [GitHub](https://github.com/storytold/pdfcraft) | [Tranonkala](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | Sarimihetsika mihetsika sy vokatra hita maso | [GitHub](https://github.com/storytold/effectcraft) | [Tranonkala](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | Fametrahana pejy sy famoahana | [GitHub](https://github.com/storytold/designcraft) | [Tranonkala](https://getartcraft.com/apps/designcraft) |
| <img src="https://raw.githubusercontent.com/storytold/figcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.figcraft.png" alt="" width="32" height="32"> | **FigCraft** | Famolavolana interface tsara sy prototyping | [GitHub](https://github.com/storytold/figcraft) | [Tranonkala](https://getartcraft.com/apps/figcraft) |
| <img src="https://raw.githubusercontent.com/storytold/wordcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.wordcraft.png" alt="" width="32" height="32"> | **WordCraft** | Fanodinana teny sy antontan-taratasy | [GitHub](https://github.com/storytold/wordcraft) | [Tranonkala](https://getartcraft.com/apps/wordcraft) |
| <img src="https://raw.githubusercontent.com/storytold/soundcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.soundcraft.png" alt="" width="32" height="32"> | **SoundCraft** | Fandraketam-peo sy fanitsiana | [GitHub](https://github.com/storytold/soundcraft) | [Tranonkala](https://getartcraft.com/apps/soundcraft) |
| <img src="https://raw.githubusercontent.com/storytold/deckcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.deckcraft.png" alt="" width="32" height="32"> | **DeckCraft** | Famelabelaran-kevitra sy tora-pasika | [GitHub](https://github.com/storytold/deckcraft) | [Tranonkala](https://getartcraft.com/apps/deckcraft) |
| <img src="https://raw.githubusercontent.com/storytold/cadcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.cadcraft.png" alt="" width="32" height="32"> | **CADCraft** | Famolavolana informatika | [GitHub](https://github.com/storytold/cadcraft) | [Tranonkala](https://getartcraft.com/apps/cadcraft) |
| <img src="https://raw.githubusercontent.com/storytold/gridcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.gridcraft.png" alt="" width="32" height="32"> | **GridCraft** | Spreadsheets sy angona | [GitHub](https://github.com/storytold/gridcraft) | [Tranonkala](https://getartcraft.com/apps/gridcraft) |
| <img src="https://raw.githubusercontent.com/storytold/texturecraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.texturecraft.png" alt="" width="32" height="32"> | **TextureCraft** | Hosodoko 3D texture | [GitHub](https://github.com/storytold/texturecraft) | [Tranonkala](https://getartcraft.com/apps/texturecraft) |
| <img src="https://raw.githubusercontent.com/storytold/craft-anything/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.craft-anything.png" alt="" width="32" height="32"> | **Craft na inona na inona** | Jereo ny fiasan'ny logiciel rehetra, dia manaova ny anao manokana | [GitHub](https://github.com/storytold/craft-anything) | [Tranonkala](https://getartcraft.com/apps/craft-anything) |
| <img src="https://raw.githubusercontent.com/tangency-labs/solidcraft/main/assets/icons/app/linux/exports/hicolor/64x64/apps/io.tangencylabs.solidcraft.png" alt="" width="32" height="32"> | **SolidCraft** | Parametric 3D CAD avy amin'ny Tangency Labs (fampiharana iombonana) | [GitHub](https://github.com/tangency-labs/solidcraft) | |
| <img src="https://raw.githubusercontent.com/storytold/anicraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.anicraft.png" alt="" width="32" height="32"> | **AniCraft** | Animation vector 2D | [GitHub: AniCraft](https://github.com/storytold/anicraft) | [Tranonkala](https://getartcraft.com/apps/anicraft) |
|  | **ArtCraft** | Famoronana sary sy horonan-tsary miaraka amin'ny AI | [GitHub: ArtCraft](https://github.com/storytold/artcraft) | [Tranonkala](https://getartcraft.com/) |
| <img src="https://raw.githubusercontent.com/storytold/craft-launcher/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.artcraft-launcher.png" alt="" width="32" height="32"> | **ArtCraft launcher** | Fantaro ary apetraho ny fampiharana Craft | [GitHub: ArtCraft mpandefa](https://github.com/storytold/craft-launcher) | [Famoahana](https://github.com/storytold/craft-launcher/releases) |
| <img src="https://raw.githubusercontent.com/storytold/fontcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.fontcraft.png" alt="" width="32" height="32"> | **FontCraft** | Mikaroka, mampitaha ary mitantana endritsoratra | [GitHub: FontCraft](https://github.com/storytold/fontcraft) |  |
| <img src="https://raw.githubusercontent.com/storytold/loopcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.loopcraft.png" alt="" width="32" height="32"> | **LoopCraft** | Beats, lamina ary hira | [GitHub: LoopCraft](https://github.com/storytold/loopcraft) |  |
| <img src="https://raw.githubusercontent.com/storytold/materialcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.materialcraft.png" alt="" width="32" height="32"> | **MaterialCraft** | Fitaovana fomba fiasa | [GitHub: MaterialCraft](https://github.com/storytold/materialcraft) | [Tranonkala](https://getartcraft.com/apps/materialcraft) |
| <img src="https://raw.githubusercontent.com/storytold/stencilcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.stencilcraft.png" alt="" width="32" height="32"> | **StencilCraft** | Famolavolana stencil sy fanomanana fanapahana | [GitHub: StencilCraft](https://github.com/storytold/stencilcraft) |  |

Ary [**ArtCraft**](https://getartcraft.com/) ny tenany, ny sary AI sy ny horonan-tsary studio ho an'ny mpanakanto izay te-hifehy tena.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Midira ao amin'ny vondrom-piarahamonina ArtCraft ao amin'ny Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Avia hanao zavatra miaraka aminay</h3>

<p align="center">
  Ny Discord no toerana ivorian'ny mpanakanto isan-karazany: olona mandoko, mitifitra, manao sary, manapaka sarimihetsika,
  karazana karazana, ary mbola fantatry ny olona izay tiany hatao. Zarao izay asanao,
  mangataha fanampiana, lazao aminay izay simba, na lazao aminay izay tianao hataon'ireo fitaovana ireo.
  Na inona na inona fitaovana ampiasainao ary na firy taona ianao no nanao izany, dia tonga soa eto ianao.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">Ny fianakaviana Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/filmcraft">FilmCraft</a>
</p>

<br>

<a name="license-and-credits"></a>

## Fahazoan-dalana sy fankasitrahana

FilmCraft dia manana lisansa roa [MIT](LICENSE-MIT) Na [Apache-2.0](LICENSE-APACHE), araka ny safidinao.
Copyright (c) 2026 ArtCraft Team and the FilmCraft contributors. Required notices are in [FANAMARIHANA](NOTICE).

Ny endritsoratra, kisary, sary ary fananana hafa mitambatra dia mitazona ny fahazoan-dàlana misokatra; voatanisa ny tsirairay
miaraka amin'ny mpanoratra, loharano ary fahazoan-dàlana ao [ATTRIBUTION.md](ATTRIBUTION.md). Trano vita amin'ny
[craft-fonts](https://github.com/storytold/craft-fonts) (famoahana ofisialy rehetra) dia mampiditra ny endri-tsoratra ihany koa
(OFL-1.1), voatanisa ao aminy [ATTRIBUTION.md](https://github.com/storytold/craft-fonts/blob/main/ATTRIBUTION.md).

**Horonantsary sy mozika ao amin'ny pikantsary:** Ny horonan-tsarimihetsika Apollo 11 an'ny NASA sy fahitalavitra avy amin'ny [images.nasa.gov](https://images.nasa.gov) (famotsorana, Foibe Fanaraha-maso ny fandefasana, eny ambonin'ny volana sy fanarenana) ary ny transcript feo an'habakabaka Apollo 11, ny Governemanta Amerikana rehetra dia miasa amin'ny sehatra ho an'ny daholobe (tsy manohana ity tetikasa ity ny NASA); *Alin'ny maty velona* (1968), *Karnavalin'ny fanahy* (1962) ary *Charade* (1963), rehetra ao amin'ny sehatra ho an'ny daholobe amerikana; *Fijery tany avy amin'ny ISS* avy amin'ny NASA; Chopin's Nocturne Op. 48 No. 1 sy Ballade No. 1, natao ho an'ny Musopen ary navoaka teo ambanin'ny CC0. Ny haino aman-jery mihitsy no tsy ao anatin'ity tahiry ity. Ny loharano sy ny antsipiriany momba ny fananana tsirairay dia ao [ATTRIBUTION.md](ATTRIBUTION.md).

FilmCraft dia fampiharana tsy miankina. Tsy misy kaody manan-tompo, kisary, sary, preset na LUTs, ary tsy misy kaody GPL na LGPL; Ny kisary dia avy amin'ny katalaogin'ny suite nahazoana alalana malalaka ary ny fananana rehetra dia nomena alalana malalaka sy nomena azy [ATTRIBUTION.md](ATTRIBUTION.md), ankoatry ny anarana ArtCraft sy ny logos, izay marika famantarana ny ArtCraft Team ampiasaina eo ambanin'ny [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt). Ny ffmpeg dia ampiasaina ho oracle fitsapana ivelany fotsiny.

Ny vidiny sy ny fotoana nitarika ny ArtCraft arakaraka ny habetsahany takiana, ny fahazoana sy ny toerana fivarotana [`docs/brand/`](docs/brand/) dia marika famantarana ny
Ekipa ArtCraft ary tsy voarakotry ity lisansa ity. Izy ireo dia azo ampiasaina afa-tsy tsy voaova, ary toy ny
Ampahany amin'ny tahiry FilmCraft, eo ambany [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt).
Ny forks sy ny dikan-teny novaina dia tsy maintsy manala azy ireo.

<br>

<p align="center">
  <a href="https://getartcraft.com/"><img alt="ArtCraft" src="docs/brand/artcraft-mark.svg" width="28"></a><br>
  <sub>Nataon'ny <a href="https://getartcraft.com/">ArtCraft</a> ekipa sy fiaraha-monina.</sub>
</p>

<a name="star-history"></a>

## Tantara kintana

[![Tabilao tantara kintana](https://api.star-history.com/svg?repos=storytold/filmcraft&type=Date&legend=top-left)](https://www.star-history.com/?repos=storytold%2Ffilmcraft&type=date&legend=top-left)
