### A Collection of [Custom OMP Themes](https://chill-astro.github.io/oh-my-posh-themes/) from My Website.

---

# #1 Minima
    
A *Simple but Universal Theme*, Built for `Speed`, `Adaptability`, `Features` and `Maximum Portability`. 

### Key Features :

- **NO NEED for Nerd Font**! ✅
- **Extremely Minimal and Fast!** ✅
- **Consistent on ALL SYSTEMS & Color Schemes!** ✅
- Handles **Root / Administrator** using `#` instead `$`! ✅
- **NO FEATURE CREEP!** Includes `Git Checks`, `Execution Time`, and `Highlighting $ / # to Red for Errors`. ✅
- **WORKS PERFECTLY** on ANY Garbage Terminal! ( Like `conhost.exe`) ! ✅

Download Link : [Minima.omp.json](https://github.com/Chill-Astro/Custom-OMP-Themes/blob/main/Minima.omp.json)

---

# #2 Bubbly

A *Modern, Minimal & Universal Theme*, Built for `Nerd Fonts`.

### Key Features :

- **Made for Color Schemes!** ✅
- Handles **Root / Administrator** using `Lightning Bolt`! ✅
- **NO FEATURE CREEP!** Includes `Git Checks`, and `Highlighting Chevron for Errors`. ✅

Download Link : [Bubbly.omp.json](https://github.com/Chill-Astro/Custom-OMP-Themes/blob/main/Bubbly.omp.json)

---

## Getting the Theme :

- Download the Theme File from Source.
- Paste it anywhere like `~/<filepath>/<theme>.omp.json` on Windows, Linux or MacOS.

---
  
## Actually Using The Theme :

<details>

<summary>See Windows Guide</summary>

- Open Powershell Profile ( Replace `notepad` with `code`, `vim` or `nvim` if Preferred ) :

        notepad $Profile # or $Profile.AllUsersAllHosts
  
- Save this Text ( Change `pwsh` to `powershell` if using `Windows Powershell` ) :

Change the Path if Needed!

        oh-my-posh --init --shell pwsh --config ~/AppData/Local/Programs/oh-my-posh/themes/<theme>.omp.json | Invoke-Expression        

- Save this and Reload `Powershell Core` or `Windows Powershell`. Enjoy! :)

</details>

<details>

<summary>See Linux Guide</summary>

- Open your `.bashrc` ( Replace `nano` with `code`, `vim` or `nvim` if Preferred ) :

        nano ~/.bashrc
  
- Save this Text at the Bottom of File Contents ( Don't Overwrite ) :

Change the Path if Needed!

        eval "$(oh-my-posh init bash --config ~/.local/share/oh-my-posh/themes/<theme>.omp.json)"        

- Save this and Type :

        source ~/.bashrc
  
Enjoy! :)

</details>

<details>

<Summary>View MacOS Guide</Summary>

¯\\\_(ツ)_/¯

</details>

---

## Credits :

- [Oh My Posh! by @jandedobbeleer](https://github.com/jandedobbeleer/oh-my-posh) : For Making Oh My Posh!

---

## Note from Developer :

A Star ⭐ will be Appreciated to Support this Project! :)

---   
