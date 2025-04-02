<script>
function updateCount() {
  const char = '✔️'; // replace with the character you want to count
  const text = document.querySelector('body').textContent;
  const regex = new RegExp(char, 'g');
  const count = (text.match(regex) || []).length;
  document.getElementById('count').innerHTML = `Occurrences of '${char}': ${count}`;
}

updateCount();
</script>

<div id="count"></div>

- test counter wiki

| Game | FSR4 | Inputs | Notes | Images | 
| ---- | :----: | :------: | ----- | :-----: |
| [Alan Wake 2](https://github.com/cdozdil/OptiScaler/wiki/Alan-Wake-II) |  ✔️ | DLSS | Win 10 crashes should be fixed with `FsrAgilitySDKUpgrade=true`, requires [Fakenvapi](Fakenvapi) and [Nukem's](Nukem's-dlssg‐to‐fsr3) FG mod enabled (set `FGType=nukems` in Optiscaler.ini, in-game **DLSS FG enabled**) | [1](https://github.com/user-attachments/assets/a6072762-3068-4403-83f6-c8024f1324a4) [2](https://github.com/user-attachments/assets/bc844918-78a9-48f1-b6ad-fce85d61ca1c) |
| Amid Evil |  ✔️  | DLSS |   |  
| Ark Survival Ascended |  ✔️  | DLSS | FG doesn't work  | [1](https://github.com/user-attachments/assets/4bd67cd4-9559-400e-b67d-6be8a32a9c1d) |  
| Assetto Corsa EVO | ✔️  | DLSS |   |  [1](https://github.com/user-attachments/assets/6f440340-b829-4502-b982-06467f37b35b) |
| Atomic Heart |  ✔️  | DLSS |   |  
| [A Plague Tale: Requiem](https://github.com/cdozdil/OptiScaler/wiki/A-Plague-Tale-Requiem) | ✔️ | DLSS | Use [Fakenvapi](Fakenvapi); with Nukem FG HUD will ghost due to no HUDless | [1](https://github.com/user-attachments/assets/83c3ee2d-0879-46a3-be14-d4e54b55c307) |
| ASKA |  ❌  | FSR  |  **DX11 game**; Crashes when applying FSR4 Upscaling  |  
| Assassin's Creed Mirage |  ✔️  | DLSS |   |

✔️✔️✔️✔️✔️✔️✔️
