# Roblox Shorts Skill v0.2 for PC

Use this AI skill to turn a story idea into a script, plan each shot, and review a Roblox-style short. Explore two finished examples, *Kairo Venn* and *The Real Demon*, and see how their scenes came together.

We’re still on **v0.2**, and we’re figuring out what works well and what needs fixing. **[Please give us your honest feedback](https://github.com/royalanimation251-collab/Skills/issues/new?title=Roblox%20Shorts%20v0.2%20PC%20feedback&body=What%20I%20tried%3A%20%0AWhat%20worked%3A%20%0AWhere%20I%20got%20stuck%3A%20%0AOne%20thing%20I%20would%20change%3A%20).** What did you try? Where did you get stuck? What would you change?

## [Download the PC skill](https://github.com/royalanimation251-collab/Skills/releases/tag/v3.8-99065612) · 5.49 GB

The original ZIP is too large for one GitHub release file. Download **all three parts** below into one new folder, then rebuild the ZIP using the Windows instructions. Keep the filenames unchanged. The `v3.8` in the filenames is the toolkit label. The skill is **v0.2**.

1. [Part 1 — roblox-shorts-v3.8.zip.001](https://github.com/royalanimation251-collab/Skills/releases/download/v3.8-99065612/roblox-shorts-v3.8.zip.001) · 1.89 GB
2. [Part 2 — roblox-shorts-v3.8.zip.002](https://github.com/royalanimation251-collab/Skills/releases/download/v3.8-99065612/roblox-shorts-v3.8.zip.002) · 1.89 GB
3. [Part 3 — roblox-shorts-v3.8.zip.003](https://github.com/royalanimation251-collab/Skills/releases/download/v3.8-99065612/roblox-shorts-v3.8.zip.003) · 1.72 GB

Allow about 17 GB of free space for the parts, rebuilt ZIP, and extracted files. Use a drive that supports files larger than 4 GB, such as NTFS or exFAT. `SHA256SUMS.txt` is optional. GitHub’s **Code → Download ZIP** and **Source code** links contain only this README.

## Rebuild the ZIP on Windows

Open the download folder in File Explorer. Type `powershell` in the address bar and press Enter. Paste this whole block and press Enter:

```powershell
& {
    $ErrorActionPreference = 'Stop'
    $zip = 'roblox-shorts-v3.8.zip'
    $expected = '99065612c965958f67c9956232809b15da424e24233bea8c45bc10a21e5d36ff'
    if (Test-Path -LiteralPath $zip) { throw 'Use a new folder so the existing ZIP is preserved.' }
    foreach ($part in '001','002','003') {
        $file = "$zip.$part"
        if (!(Test-Path -LiteralPath $file -PathType Leaf)) { throw "Missing $file" }
    }
    cmd /d /c "copy /b $zip.001+$zip.002+$zip.003 $zip"
    if ($LASTEXITCODE -ne 0) { throw 'Copy failed. Check the drive format and free space.' }
    if ((Get-FileHash -LiteralPath $zip -Algorithm SHA256).Hash -ne $expected) {
        throw 'Checksum mismatch. Do not extract this ZIP. Check the parts as described below.'
    }
    'Verified: roblox-shorts-v3.8.zip is ready to extract.'
}
```

After **Verified** appears, right-click `roblox-shorts-v3.8.zip` and choose **Extract All**. The rebuilt ZIP is 5,494,713,930 bytes.

**If verification fails:** [Download the optional checksums](https://github.com/royalanimation251-collab/Skills/releases/download/v3.8-99065612/SHA256SUMS.txt). Run `Get-FileHash .\roblox-shorts-v3.8.zip.00* | Format-List` and compare each hash with `SHA256SUMS.txt`. Download any missing or mismatched parts again and retry in a fresh folder.

## Try the skill

Open the extracted `roblox-shorts-v3.8` folder in your AI coding assistant. Ask it to read `DEEPSEEK.md` and `.opencode/skills/roblox-shorts/SKILL.md`, then try this prompt:

> Plan a 30-second Roblox short about a kid who can hear tomorrow’s school announcements. Give me three different endings.

Rendering new videos requires a separate engine setup. The Kairo workflow also requires an NVIDIA RTX GPU.
