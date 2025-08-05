# Minify mod development

## File Structure

Read [VPK Basics](https://github.com/Egezenn/dota2-minify/wiki/Dota2-Modding-Tutorials#vpk-basics) first. You should understand what steam file extensions look like and what the VPK folder is.

In Minify mods are the folders you find in your "mods" directory. Every mod in Minify uses this structure.

```plaintext
ExampleMod
   /files/<files>
   blacklist.txt
   styling.txt
   notes_<locale>.txt
```

> [!NOTE]
> For blacklist mods which replace stuff, add "Mute" or "Remove" words in front of the mod, it'll patch them last to resolve any conflicts.

> [!TIP]
> Comments are done via `#` prefix.

***

### files

These are files that will simply be put into the VPK. They should already be compiled.
***

### blacklist.txt

Any paths you add here will be replaced by blank files, it is how you prevent sounds, particles, models, textures...etc from loading into the game.

```plaintext
sounds\ambient\horn_dire.vsnd_c
sounds\ambient\horn_radiant.vsnd_c
```

- The supported files that can be replaced are extensions inside the **"bin/blank-files"** folder of the project.
- Minify validates you are using correct extensions in your paths.
- It _does not_ check if the path exists in the VPK so for example if you typed `path\to\randomfile.vsnd_c` it would still be created and no warnings will be shown so make sure you have no typos.
- Lines beginning with # are treated as comments

#### @@ prefix

Adding @@ **at the beginning** lets you use a URL to fetch paths from your text file online. This is useful if others are using your mods because you wouldn't need to send everyone your updated files.

```plaintext
@@https://www.example.com/blacklist.txt
```

#### >> prefix

Adding >> **at the beginning** will blacklist everything in a folder in the VPK.

```plaintext
>>particles\prime
```

- Be careful because dota might be adding files to your blacklisted folders in future updates. So use it on very specific folders that don't add new features.

#### \*\* prefix

Adding \*\* **at the beginning** will blacklist everything using RegExp.

```plaintext
**taunt.*\.vsnd_c
```

- Use this feature carefully, otherwise you can end up with too big of a blacklist data.

***

### styling.txt

Apply your own custom CSS to the panorama and any other .vcss files steam uses. [Valve Panorama Wiki](https://developer.valvesoftware.com/wiki/Dota_2_Workshop_Tools/Panorama)

#### Example

```plaintext
panorama\styles\hud\dota_hud_top_bar @@ DOTATopBar{ui-scale: 75%;} #TimeOfDay{ui-scale: 125%;} #TimeOfDayBG{ui-scale: 125%;}
```

| Path                                   |  Divider  |                                                                                  Style |
|----------------------------------------|:---------:|---------------------------------------------------------------------------------------:|
| `panorama\styles\hud\dota_hud_top_bar` |   `@@`    | `DOTATopBar{ui-scale: 75%;} #TimeOfDay{ui-scale: 125%;} #TimeOfDayBG{ui-scale: 125%;}` |

- Minify validates styling.txt paths exist before extracting.
- It _does not_ validate your CSS because Panorama uses their own CSS rulesets and a validator would have to be written from scratch. If it doesn't work you probably made a typo. Test how everything looks with the Panorama first.
- It is possible to link a remote `styling.txt` like with `blacklist.txt`
- By appending `!` prefix, you can modify files from the `core` pak instead of the `game` pak.

## Adding your mod

Simply create a folder in `dota2-minify/mods` for example `MyMod` in the format used by Minify.

## Source2Viewer

This project requires the binaries of `Source2Viewer-CLI`. These files are downloaded automatically (on Windows and Linux) when you launch the application.

To get them binaries manually, go to [here](https://github.com/SteamDatabase/ValveResourceFormat/releases/latest), download the corresponding **CLI** archive for your computer and extract the files into your Minify folder.

## Compiling Minify

1. [Download Python 3.12+](https://www.python.org/downloads/) (any version that is not too new or too old should work)

2. Install requirements `pip install -r requirements.txt`

3. Imitate the [release workflow](https://github.com/Egezenn/dota2-minify/blob/main/.github/workflows/release.yml)

## Using Minify with a different language in Dota2

### Semi-automatic
1. Set desired in-game language in Minify
<img width="494" height="300" alt="image" src="https://github.com/user-attachments/assets/edef2ec4-f70c-408a-afbc-abf349518e75" />


2. Patch using Minify (after selecting mods you want to use)


3. Set Dota 2 Launch Option using provided command
<img width="494" height="300" alt="image" src="https://github.com/user-attachments/assets/3e5e7672-7d1f-49ca-8f56-0f057a1c3975" />
<img width="818" height="510" alt="image" src="https://github.com/user-attachments/assets/16d86471-4f1e-4e11-ad39-ceb6f613c878" />


> [!NOTE]
> Make sure only one -language \<language of your choosing\> is used

### Manual 
1. Patch using Minify (after selecting mods you want to use)
2. Go to your Steam Launch Options
3. Set your launch option to "-language \<language of your choosing\>"
4. Navigate to `Steam\steamapps\common\dota 2 beta\game\dota_minify`
5. Copy the `pak66_dir.vpk` file into `Steam\steamapps\common\dota 2 beta\game\dota_<language>`

> [!NOTE]
> You can rename any `pakXX_dir.vpk`, to any digits of your liking. The pak with the highest number will overwrite/have priority over the previous ones.

You must also have the language pack installed in Windows.

### Valid Languages

| Language                                         | Name       |
|--------------------------------------------------|------------|
| 한국어 (Korean)                                     | koreana    |
| 简体中文 (Simplified Chinese)                    | schinese   |
| 繁體中文 (Traditional Chinese)                   | tchinese   |
| Português Brasileiro (Brazilian Portuguese)      | brazilian  |
| Español latinoamericano (Latin American Spanish) | latam      |
| Русский (Russian)                                | russian    |
| Español (Spanish)                                | spanish    |
| Français (French)                                | french     |
| Italiano (Italian)                               | italian    |
| Deutsch (German)                                 | german     |
| Ελληνικά (Greek)                                 | greek      |
| ไทย (Thai)                                       | thai       |
| 日本語 (Japanese)                                | japanese   |
| Português (Portuguese)                           | portuguese |
| Polski (Polish)                                  | polish     |
| Dansk (Danish)                                   | danish     |
| Nederlands (Dutch)                               | dutch      |
| Suomi (Finnish)                                  | finnish    |
| Norsk (Norwegian)                                | norwegian  |
| Svenska (Swedish)                                | swedish    |
| Čeština (Czech)                                  | czech      |
| Magyar (Hungarian)                               | hungarian  |
| Română (Romanian)                                | romanian   |
| Български (Bulgarian)                            | bulgarian  |
| Türkçe (Turkish)                                 | turkish    |
| Українська (Ukrainian)                           | ukrainian  |
| Tiếng Việt (Vietnamese)                          | vietnamese |
