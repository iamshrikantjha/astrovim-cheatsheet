## 🎛️ UI/UX Toggles (Customize Your Experience)

*AstroNvim provides extensive UI customization - toggle these features on/off:*

### Editor Behavior
| Action | Keys | Description |
|--------|------|-------------|
| **Toggle Autopairs** | `<leader>ua` | Auto-close brackets/quotes |
| **Toggle Autocompletion (buffer)** | `<leader>uc` | Buffer completion |
| **Toggle Autocompletion (global)** | `<leader>uC` | Global completion |
| **Toggle Autoformatting (buffer)** | `<leader>uf` | Buffer formatting |
| **Toggle Autoformatting (global)** | `<leader>uF` | Global formatting |
| **Toggle Paste Mode** | `<leader>up` | Paste mode |
| **Toggle Spellcheck** | `<leader>us` | Spell checking |
| **Toggle Wrap** | `<leader>uw` | Line wrapping |

### Visual Elements
| Action | Keys | Description |
|--------|------|-------------|
| **Toggle Background** | `<leader>ub` | Dark/light background |
| **Toggle Diagnostics** | `<leader>ud` | Show/hide diagnostics |
| **Toggle Signcolumn** | `<leader>ug` | Git signs column |
| **Toggle Foldcolumn** | `<leader>u>` | Fold indicators |
| **Toggle Statusline** | `<leader>ul` | Bottom status bar |
| **Toggle Tabline** | `<leader>ut` | Top buffer tabs |
| **Change Line Numbering** | `<leader>un` | Cycle number modes |
| **Toggle Indent Guides** | `<leader>u|` | Indent lines |
| **Toggle Conceal** | `<leader>uS` | Hide markup syntax |
| **Toggle URL Highlighting** | `<leader>uu` | Highlight URLs |
| **Toggle Color Highlighting** | `<leader>uz` | Color code preview |
| **Toggle Zen Mode** | `<leader>uZ` | Distraction-free mode |

### LSP Features
| Action | Keys | Description |
|--------|------|-------------|
| **Toggle Inlay Hints (buffer)** | `<leader>uh` | Type hints (current buffer) |
| **Toggle Inlay Hints (global)** | `<leader>uH` | Type hints (all buffers) |
| **Toggle CodeLens** | `<leader>uL` | Code lens information |
| **Toggle Reference Highlighting (buffer)** | `<leader>ur` | Highlight references |
| **Toggle Reference Highlighting (global)** | `<leader>uR` | Global reference highlighting |
| **Toggle Syntax Highlighting (buffer)** | `<leader>uy` | Syntax colors |
| **Toggle LSP Semantic Tokens** | `<leader>uY` | Semantic highlighting |
| **Toggle Diagnostics Virtual Text** | `<leader>uv` | Inline diagnostic text |
| **Toggle Diagnostics Virtual Lines** | `<leader>uV` | Diagnostic lines |

### Notifications & Root Detection
| Action | Keys | Description |
|--------|------|-------------|
| **Toggle Notifications** | `<leader>uN` | Enable/disable notifications |
| **Dismiss Notifications** | `<leader>uD` | Clear current notifications |
| **Toggle Auto Root Detection** | `<leader>uA` | Auto-detect project root |
| **Toggle Indent Setting** | `<leader>ui` | Indent configuration |

### Escape Key Alternatives
| Action | Keys | Description |
|--------|------|-------------|
| **Escape to Normal Mode** | `jj` or `jk` | Quick escape from insert mode |

### Completion Controls
| Action | Keys | Description |
|--------|------|-------------|
| **Open Completion Menu** | `<Ctrl+Space>` | Trigger completions |
| **Select Completion** | `<Enter>` | Accept suggestion |
| **Next Completion** | `<Down>`, `<Ctrl+n>`, `<Ctrl+j>`, `<Tab>` | Navigate down |
| **Previous Completion** | `<Up>`, `<Ctrl+p>`, `<Ctrl+k>`, `<Shift+Tab>` | Navigate up |
| **Cancel Completion** | `<Ctrl+e>` | Close completion menu |
| **Scroll Up Docs** | `<Ctrl+u>` | Scroll completion docs up |
| **Scroll Down Docs** | `<Ctrl+d>` | Scroll completion docs down |
| **Next Snippet Location** | `<Tab>` | Jump to next snippet field |
| **Previous Snippet Location** | `<Shift+Tab>` | Jump to previous snippet field |

## 🎯 Pro Tips for VS Code Users

### Essential AstroNvim Commands
```bash
:checkhealth          # Diagnose any issues
:AstroUpdate          # Update AstroNvim configuration
:Mason                # Install/manage LSP servers
:Lazy                 # Manage plugins
:Telescope            # Open fuzzy finder menu
```

### Quick Reference Card
**Most Used Mappings (memorize these first):**
- `<leader>e` - File explorer
- `<leader>ff` - Find files  
- `<leader>fw` - Find in workspace
- `<leader>bb` - Buffer picker
- `<leader>/` - Comment line
- `<leader>lf` - Format code
- `gd` - Go to definition
- `K` - Show hover documentation
- `<leader>tl` - Open LazyGit

### Muscle Memory Tips

1. **Leader Key is Space**: Unlike many Vim configs, AstroNvim uses Space as leader
2. **Think in Categories**: 
   - `<leader>f*` = Find/Search operations
   - `<leader>l*` = LSP operations  
   - `<leader>g*` = Git operations
   - `<leader>t*` = Terminal operations
   - `<leader>u*` = UI toggles
   - `<leader>b*` = Buffer operations
3. **Use WhichKey**: Just press `<leader>` and wait - it shows all available options
4. **Telescope is Your Friend**: `<leader>fk` shows all keymaps, `<leader>fC` shows all commands

---

*💡 **Remember**: This cheatsheet covers the official AstroNvim mappings. You can customize any of these in your user configuration. AstroNvim is designed to feel familiar to VS Code users while providing the power of Vim!*# 🚀 Complete VS Code to AstroNvim Cheatsheet

*Your ultimate guide to switching from VS Code to AstroNvim with Vim motions*

---

## 🔧 Basic Setup
```bash
# Install AstroNvim
git clone https://github.com/AstroNvim/AstroNvim ~/.config/nvim
nvim  # First run will auto-install everything
```

**Leader Key**: `<Space>` (default in AstroNvim)

---

## 🎯 Vim Modes Quick Reference
| Mode | Description | Enter | Exit |
|------|-------------|--------|------|
| **Normal** | Navigation & commands | `<Esc>` | - |
| **Insert** | Text editing | `i`, `a`, `o` | `<Esc>` |
| **Visual** | Text selection | `v`, `V`, `<C-v>` | `<Esc>` |
| **Command** | Run commands | `:` | `<Esc>` |

---

## 📂 File & Project Management

| VS Code Action | VS Code Keys | AstroNvim Keys | Vim Alternative |
|----------------|--------------|----------------|-----------------|
| **File Explorer** | `Ctrl+B` | `<leader>e` | `:Explore` |
| **File Explorer Focus** | - | `<leader>o` | - |
| **Quick Open File** | `Ctrl+P` | `<leader>ff` | `:find filename` |
| **Recent Files** | `Ctrl+R` | `<leader>fo` | `:oldfiles` |
| **Recent Files (current dir)** | - | `<leader>fO` | - |
| **New File** | `Ctrl+N` | `<leader>n` | `:new` |
| **Rename Current File** | `F2` | `<leader>R` | - |
| **Save File** | `Ctrl+S` | `<Ctrl+s>` | `:write` |
| **Force Quit** | `Alt+F4` | `<Ctrl+q>` | `:q!` |
| **Close File** | `Ctrl+W` | `<leader>c` | `:q` |
| **Close All** | `Ctrl+K W` | `:qa` | `:qall` |
| **Smart Find (buffers/recent/files)** | - | `<leader>fs` | - |

---

## 🔍 Search & Replace

| VS Code Action | VS Code Keys | AstroNvim Keys | Vim Motion |
|----------------|--------------|----------------|------------|
| **Find in File** | `Ctrl+F` | `/pattern` | `/pattern` |
| **Find Next** | `F3` | `n` | `n` |
| **Find Previous** | `Shift+F3` | `N` | `N` |
| **Find & Replace** | `Ctrl+H` | `:%s/old/new/gc` | `:%s/old/new/g` |
| **Find in Project** | `Ctrl+Shift+F` | `<leader>fw` | `:grep pattern` |
| **Find in Project (hidden files)** | - | `<leader>fW` | - |
| **Find Word Under Cursor** | `Ctrl+F3` | `*` or `<leader>fc` | `*` |
| **Clear Search Highlight** | `Esc` | `<leader>h` | `:noh` |
| **Live Grep** | - | `<leader>fw` | - |
| **Find Lines** | - | `<leader>fl` | - |
| **Resume Previous Search** | - | `<leader>f<Enter>` | - |

---

## ✂️ Copy, Cut, Paste & Text Manipulation

### Basic Operations
| VS Code Action | VS Code Keys | AstroNvim Keys | Vim Motion |
|----------------|--------------|----------------|------------|
| **Copy Line** | `Ctrl+C` | `yy` | `yy` |
| **Copy Word** | `Ctrl+C` (select) | `yiw` | `yaw` (with spaces) |
| **Copy to End of Line** | `Shift+End, Ctrl+C` | `y$` | `Y` |
| **Copy Paragraph** | Select + `Ctrl+C` | `yip` | `yap` (with spaces) |
| **Cut Line** | `Ctrl+X` | `dd` | `dd` |
| **Cut Word** | `Ctrl+X` (select) | `diw` | `daw` (with spaces) |
| **Paste** | `Ctrl+V` | `p` | `P` (before cursor) |
| **Paste Above** | - | `P` | `P` |

### Advanced Copy/Cut Operations
| Action | Vim Keys | Description |
|--------|----------|-------------|
| **Copy Inside Quotes** | `yi"` or `yi'` | Copy text inside quotes |
| **Copy Inside Brackets** | `yi(`, `yi[`, `yi{` | Copy inside brackets |
| **Copy Around Brackets** | `ya(`, `ya[`, `ya{` | Copy including brackets |
| **Copy Function** | `yif` | Copy inside function |
| **Copy Until Character** | `yt,` | Copy until comma |
| **Copy From Character** | `yf,` | Copy including comma |

---

## 🎯 Navigation & Movement

### Basic Movement
| VS Code Action | VS Code Keys | Vim Keys | Description |
|----------------|--------------|----------|-------------|
| **Move Left/Right** | `←/→` | `h/l` | Character movement |
| **Move Up/Down** | `↑/↓` | `j/k` | Line movement |
| **Word Forward** | `Ctrl+→` | `w` | Next word start |
| **Word Backward** | `Ctrl+←` | `b` | Previous word start |
| **End of Word** | - | `e` | End of current word |
| **Line Start** | `Home` | `0` or `^` | `0`=absolute, `^`=first non-blank |
| **Line End** | `End` | `$` | End of line |

### Advanced Navigation
| Action | Vim Keys | Description |
|--------|----------|-------------|
| **Top of File** | `gg` | Go to first line |
| **Bottom of File** | `G` | Go to last line |
| **Go to Line** | `:42` | Go to line 42 |
| **Page Down** | `Ctrl+f` | Full page down |
| **Page Up** | `Ctrl+b` | Full page up |
| **Half Page Down** | `Ctrl+d` | Half page down |
| **Half Page Up** | `Ctrl+u` | Half page up |
| **Next Paragraph** | `}` | Jump to next paragraph |
| **Previous Paragraph** | `{` | Jump to previous paragraph |
| **Matching Bracket** | `%` | Jump to matching bracket |

---

## ✏️ Editing & Text Manipulation

### Insertion Modes
| Action | Vim Keys | Description |
|--------|----------|-------------|
| **Insert at Cursor** | `i` | Enter insert mode |
| **Insert at Line Start** | `I` | Insert at beginning |
| **Append After Cursor** | `a` | Append mode |
| **Append at Line End** | `A` | Append at end |
| **New Line Below** | `o` | Open line below |
| **New Line Above** | `O` | Open line above |

### VS Code Editing Equivalents
| VS Code Action | VS Code Keys | AstroNvim Keys | Vim Motion |
|----------------|--------------|----------------|------------|
| **Duplicate Line** | `Shift+Alt+↓` | `yyp` | `yyp` |
| **Move Line Down** | `Alt+↓` | `:m .+1<CR>==` | `ddp` |
| **Move Line Up** | `Alt+↑` | `:m .-2<CR>==` | `ddkP` |
| **Delete Line** | `Ctrl+Shift+K` | `dd` | `dd` |
| **Delete Word** | `Ctrl+Delete` | `dw` | `daw` (with spaces) |
| **Delete to Line End** | `Ctrl+K` | `D` or `d$` | `D` |
| **Join Lines** | - | `J` | `J` |
| **Undo** | `Ctrl+Z` | `u` | `u` |
| **Redo** | `Ctrl+Y` | `<C-r>` | `<C-r>` |

---

## 🎨 Selection & Visual Mode

| VS Code Action | VS Code Keys | AstroNvim Keys | Description |
|----------------|--------------|----------------|-------------|
| **Select All** | `Ctrl+A` | `ggVG` | Select entire file |
| **Select Line** | `Ctrl+L` | `V` | Visual line mode |
| **Select Word** | `Ctrl+D` | `viw` | Select word |
| **Select Paragraph** | - | `vip` | Select paragraph |
| **Column Selection** | `Alt+Click` | `<C-v>` | Block visual mode |
| **Extend Selection** | `Shift+↑/↓` | `V` then `j/k` | Extend line selection |

### Visual Mode Commands
| Action | Keys | Description |
|--------|------|-------------|
| **Indent** | `>` | Indent selected text |
| **Unindent** | `<` | Unindent selected text |
| **Comment** | `gc` | Toggle comment |
| **Uppercase** | `gU` | Convert to uppercase |
| **Lowercase** | `gu` | Convert to lowercase |

---

## 🖥️ Buffers & Tabs (VS Code Tabs)

| VS Code Action | VS Code Keys | AstroNvim Keys | Command |
|----------------|--------------|----------------|---------|
| **Next Tab** | `Ctrl+Tab` | `]b` | `:bnext` |
| **Previous Tab** | `Ctrl+Shift+Tab` | `[b` | `:bprev` |
| **Move Buffer Right** | - | `>b` | - |
| **Move Buffer Left** | - | `<b` | - |
| **Buffer Picker** | - | `<leader>bb` | Telescope buffers |
| **Close Current Tab** | `Ctrl+W` | `<leader>c` | `:bdelete` |
| **Close All Buffers Except Current** | - | `<leader>bc` | - |
| **Close All Buffers** | - | `<leader>bC` | - |
| **Delete Buffer (Interactive)** | - | `<leader>bd` | - |
| **Close Buffers to Left** | - | `<leader>bl` | - |
| **Go to Previous Buffer** | - | `<leader>bp` | - |
| **Close Buffers to Right** | - | `<leader>br` | - |
| **Sort Buffers by Extension** | - | `<leader>bse` | - |
| **Sort Buffers by Number** | - | `<leader>bsi` | - |
| **Sort Buffers by Modification** | - | `<leader>bsm` | - |
| **Sort Buffers by Full Path** | - | `<leader>bsp` | - |
| **Sort Buffers by Relative Path** | - | `<leader>bsr` | - |
| **Open Buffer in H-Split** | - | `<leader>b\` | - |
| **Open Buffer in V-Split** | - | `<leader>b|` | - |

### Real Vim Tabs
| Action | Keys | Description |
|--------|------|-------------|
| **Next Tab** | `]t` | Next vim tab |
| **Previous Tab** | `[t` | Previous vim tab |

---

## 🪟 Windows & Splits

| VS Code Action | VS Code Keys | AstroNvim Keys | Command |
|----------------|--------------|----------------|---------|
| **Split Vertical** | `Ctrl+\` | `|` | `:vsplit` |
| **Split Horizontal** | - | `\` | `:split` |
| **Move Up Window** | - | `<Ctrl+k>` | Window up |
| **Move Down Window** | - | `<Ctrl+j>` | Window down |
| **Move Left Window** | - | `<Ctrl+h>` | Window left |
| **Move Right Window** | - | `<Ctrl+l>` | Window right |
| **Resize Up** | - | `<Ctrl+Up>` | Increase height |
| **Resize Down** | - | `<Ctrl+Down>` | Decrease height |
| **Resize Left** | - | `<Ctrl+Left>` | Decrease width |
| **Resize Right** | - | `<Ctrl+Right>` | Increase width |
| **Close Split** | `Ctrl+W` | `<C-w>c` | `:close` |
| **Max Current Split** | - | `<C-w>_` | Maximize height |
| **Equal Splits** | - | `<C-w>=` | Equal size |

---

## 🧠 IntelliSense & LSP

| VS Code Action | VS Code Keys | AstroNvim Keys | Description |
|----------------|--------------|----------------|-------------|
| **Trigger Suggestions** | `Ctrl+Space` | `<C-Space>` | Show completions |
| **Go to Definition** | `F12` | `gd` | Jump to definition |
| **Go to Declaration** | - | `gD` | Go to declaration |
| **Go to Type Definition** | - | `gy` | Go to type def |
| **Go to Implementation** | - | `gri` | Go to implementation |
| **Go to References** | `Shift+F12` | `grr` or `<leader>lR` | Show references |
| **Rename Symbol** | `F2` | `grn` or `<leader>lr` | Rename |
| **Format Document** | `Shift+Alt+F` | `<leader>lf` | Format |
| **Show Hover** | Hover | `K` | Show documentation |
| **Signature Help** | - | `<leader>lh` | Show signature |
| **Code Actions** | `Ctrl+.` | `gra` or `<leader>la` | Code actions |
| **Source Code Actions** | - | `<leader>lA` | Source actions |
| **Line Diagnostics** | - | `gl` or `<leader>ld` | Show line diagnostics |
| **All Diagnostics** | - | `<leader>lD` | All diagnostics |
| **Document Symbols** | `Ctrl+Shift+O` | `<leader>ls` or `gO` | Document symbols |
| **Workspace Symbols** | `Ctrl+T` | `<leader>lG` | Workspace symbols |
| **Symbols Outline** | - | `<leader>lS` | Toggle outline |
| **LSP Info** | - | `<leader>li` | LSP information |

### Diagnostics Navigation
| Action | Keys | Description |
|--------|------|-------------|
| **Next Diagnostic** | `]d` | Next diagnostic |
| **Previous Diagnostic** | `[d` | Previous diagnostic |
| **Next Error** | `]e` | Next error |
| **Previous Error** | `[e` | Previous error |
| **Next Warning** | `]w` | Next warning |
| **Previous Warning** | `[w` | Previous warning |
| **Next Document Symbol** | `]y` | Next symbol |
| **Previous Document Symbol** | `[y` | Previous symbol |

---

## 🐛 Debugging (DAP)

| VS Code Action | VS Code Keys | AstroNvim Keys | Description |
|----------------|--------------|----------------|-------------|
| **Start/Continue Debug** | `F5` | `<leader>dc` or `<F5>` | Start/continue |
| **Pause Debugger** | - | `<leader>dp` or `<F6>` | Pause execution |
| **Restart Debugger** | `Ctrl+F5` | `<leader>dr` or `<Ctrl+F5>` | Restart session |
| **Run to Cursor** | - | `<leader>ds` | Run to cursor |
| **Close Session** | - | `<leader>dq` | Close debug session |
| **Terminate** | `Shift+F5` | `<leader>dQ` or `<Shift+F5>` | Force terminate |
| **Toggle Breakpoint** | `F9` | `<leader>db` or `<F9>` | Set breakpoint |
| **Conditional Breakpoint** | - | `<leader>dC` or `<Shift+F9>` | Conditional breakpoint |
| **Clear Breakpoints** | - | `<leader>dB` | Clear all breakpoints |
| **Step Over** | `F10` | `<leader>do` or `<F10>` | Step over |
| **Step Into** | `F11` | `<leader>di` or `<F11>` | Step into |
| **Step Out** | `Shift+F11` | `<leader>dO` or `<Shift+F11>` | Step out |
| **Evaluate Expression** | - | `<leader>dE` | Evaluate expression |
| **Toggle REPL** | - | `<leader>dR` | Toggle debug REPL |
| **Toggle Debug UI** | - | `<leader>du` | Toggle debug UI |
| **Debug Hover** | - | `<leader>dh` | Debug hover info |

---

## 📁 File Explorer

| Action | AstroNvim Keys | Description |
|--------|----------------|-------------|
| **Toggle Explorer** | `<leader>e` | Open/close file tree |
| **Create File** | `a` | Add new file |
| **Create Directory** | `A` | Add new folder |
| **Rename** | `r` | Rename file/folder |
| **Delete** | `d` | Delete file/folder |
| **Copy** | `c` | Copy file |
| **Cut** | `x` | Cut file |
| **Paste** | `p` | Paste file |
| **Refresh** | `R` | Refresh tree |

---

## 🔧 Git Integration

| VS Code Action | VS Code Keys | AstroNvim Keys | Description |
|----------------|--------------|----------------|-------------|
| **Git Status** | `Ctrl+Shift+G` | `<leader>gt` | Git status |
| **Git Branches** | - | `<leader>gb` | Browse branches |
| **Git Commits (repo)** | - | `<leader>gc` | Repository commits |
| **Git Commits (file)** | - | `<leader>gC` | Current file commits |
| **Git Browse/Open** | - | `<leader>go` | Open in browser |
| **Git Stash** | - | `<leader>gT` | Git stash |
| **Next Git Hunk** | - | `]g` | Next git change |
| **Previous Git Hunk** | - | `[g` | Previous git change |

*Note: For more git operations, AstroNvim integrates with LazyGit via `<leader>tl`*

---

## 🎨 Comments & Code Folding

| VS Code Action | VS Code Keys | AstroNvim Keys | Description |
|----------------|--------------|----------------|-------------|
| **Toggle Line Comment** | `Ctrl+/` | `<leader>/` | Comment/uncomment line |
| **Comment Selection** | `Ctrl+/` | `gc` | Comment selection |
| **Insert Comment Below** | - | `gco` | New comment below |
| **Insert Comment Above** | - | `gcO` | New comment above |
| **Fold** | `Ctrl+Shift+[` | `zc` | Close fold |
| **Unfold** | `Ctrl+Shift+]` | `zo` | Open fold |
| **Fold All** | `Ctrl+K Ctrl+0` | `zM` | Close all folds |
| **Unfold All** | `Ctrl+K Ctrl+J` | `zR` | Open all folds |

---

## 🔍 Advanced Search Patterns

| Pattern | Description | Example |
|---------|-------------|---------|
| **Exact Word** | `\<word\>` | `/\<function\>` |
| **Case Insensitive** | `/pattern\c` | `/TODO\c` |
| **Beginning of Line** | `^pattern` | `/^import` |
| **End of Line** | `pattern$` | `/;$` |
| **Any Character** | `.` | `/t.st` matches "test", "tast" |
| **Multiple Options** | `pattern1\|pattern2` | `/foo\|bar` |

---

## ⚡ AstroNvim Specific Features

### Dashboard & Session Management
| Action | Keys | Description |
|--------|------|-------------|
| **Dashboard (Home)** | `<leader>h` | Open dashboard |
| **Save Session** | `<leader>Ss` | Save current session |
| **Load Last Session** | `<leader>Sl` | Load last session |
| **Delete Session** | `<leader>Sd` | Delete session |
| **Delete Directory Session** | `<leader>SD` | Delete directory session |
| **Search Sessions** | `<leader>Sf` | Find sessions |
| **Search Directory Sessions** | `<leader>SF` | Find directory sessions |
| **Load Current Dir Session** | `<leader>S.` | Load current directory session |

### Package Management
| Action | Keys | Description |
|--------|------|-------------|
| **Update Lazy & Mason** | `<leader>pa` | Update all packages |
| **Plugins Install** | `<leader>pi` | Install plugins |
| **Mason Installer** | `<leader>pm` | Open Mason installer |
| **Mason Updater** | `<leader>pM` | Update Mason packages |
| **Plugins Status** | `<leader>ps` | Show plugin status |
| **Plugins Sync** | `<leader>pS` | Sync plugins |
| **Check Plugin Updates** | `<leader>pu` | Check for updates |
| **Update Plugins** | `<leader>pU` | Update plugins |

### Telescope (Advanced Search)
| Action | Keys | Description |
|--------|------|-------------|
| **Resume Previous Search** | `<leader>f<Enter>` | Resume last search |
| **Marks** | `<leader>f'` | Search marks |
| **AstroNvim Config Files** | `<leader>fa` | Search config files |
| **Commands** | `<leader>fC` | Search commands |
| **Find Files (with hidden)** | `<leader>fF` | Include hidden files |
| **Git Tracked Files** | `<leader>fg` | Git tracked only |
| **Help Tags** | `<leader>fh` | Search help |
| **Keymaps** | `<leader>fk` | Search keymaps |
| **Man Pages** | `<leader>fm` | Search manual pages |
| **Notifications** | `<leader>fn` | Search notifications |
| **Projects** | `<leader>fp` | Search projects |
| **Registers** | `<leader>fr` | Search registers |
| **Colorschemes** | `<leader>ft` | Change theme |
| **Undo History** | `<leader>fu` | Browse undo history |

### Terminal Management
| Action | Keys | Description |
|--------|------|-------------|
| **Floating Terminal** | `<leader>tf` | Open floating terminal |
| **Horizontal Terminal** | `<leader>th` | Horizontal split terminal |
| **Vertical Terminal** | `<leader>tv` | Vertical split terminal |
| **Toggle LazyGit** | `<leader>tl` | Open LazyGit |
| **Toggle Node** | `<leader>tn` | Node REPL |
| **Toggle Python** | `<leader>tp` | Python REPL |
| **Toggle btm (bottom)** | `<leader>tt` | System monitor |
| **Toggle Current Terminal** | `<F7>` or `<C-'>` | Toggle terminal |

### List Management (Quickfix & Local Lists)
| Action | Keys | Description |
|--------|------|-------------|
| **Open Quickfix List** | `<leader>xq` | Show quickfix |
| **Next Quickfix** | `]q` | Next quickfix item |
| **Previous Quickfix** | `[q` | Previous quickfix item |
| **Last Quickfix** | `]Q` | Last quickfix item |
| **First Quickfix** | `[Q` | First quickfix item |
| **Open Local List** | `<leader>xl` | Show location list |
| **Next Local List** | `]l` | Next location item |
| **Previous Local List** | `[l` | Previous location item |
| **Last Local List** | `]L` | Last location item |
| **First Local List** | `[L` | First location item |

---

## 🚀 Pro Tips

### Text Objects (Super Powerful!)
- `ciw` - Change inside word
- `ci"` - Change inside quotes  
- `ci(` - Change inside parentheses
- `ca{` - Change around braces (including braces)
- `cit` - Change inside HTML/XML tag
- `cip` - Change inside paragraph

### Macros (Record & Replay)
- `qa` - Start recording macro 'a'
- `q` - Stop recording
- `@a` - Replay macro 'a'
- `@@` - Replay last macro

### Marks & Jumps
- `ma` - Set mark 'a'
- `'a` - Jump to mark 'a'
- `''` - Jump back to previous position
- `<C-o>` - Go to older position
- `<C-i>` - Go to newer position

### Multiple Cursors (VS Code Style)
- `<C-n>` - Select next occurrence
- `<C-x>` - Skip current, select next
- `<C-p>` - Go back to previous

---

## 🎯 Muscle Memory Tips

1. **Start with Normal Mode**: Always return to normal mode after editing
2. **Use Relative Numbers**: `:set relativenumber` for quick jumping
3. **Practice Text Objects**: They're more powerful than VS Code selections
4. **Think in Verbs + Nouns**: `d`(delete) + `iw`(inside word) = delete word                               
5. **Use Vim Motions in VS Code**: Install vim extension to practice

---

*💡 Remember: AstroNvim is pre-configured, so most plugins and LSP features work out of the box. Focus on learning the motions first, then customize as needed!*
