# Welcome to OcuTweaks!

## Installation
### Requirements
- [Git](https://git-scm.com/download/win)
- [Node.js](https://nodejs.org/en/download)

When both requirements are installed, proceed to the instructions.

### Instructions
1. Open the File Explorer and navigate to where you want your OcuTweaks installation to be located.
2. Replace the text in the address bar with the command below, hit Enter, and accept the UAC prompt.
![](https://cdn.discordapp.com/attachments/558842854462717954/904579148373172244/unknown.png)

**Install Command**
```ps
powershell -Command "Start-Process cmd -Verb RunAs -ArgumentList /c, cd, "$PWD", `&`&, git, clone, https://github.com/OcuTweaks/OcuTweaks.git", `&`&, cd, OcuTweaks, `&`&, npm, i, `&`&, npm, run, inject, `&`&, pause"
```