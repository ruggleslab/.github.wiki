
## **4. Setting Up R in VSCode**

### 4.1 Define R Paths in VSCode:
Update `.vscode/settings.json`:

```json
{
    "r.rterm.linux": "/path/to/R",
    "r.lsp.path": "/path/to/R"
}
```

### 4.2 Open Conda R:
```bash
conda activate r_env
```

### 4.3 Link Your `.Rprofile`:

Add the following lines to `.Rprofile`:

```R
Sys.setenv(TERM_PROGRAM = "vscode")
source("/path/to/your/.vscode-R/init.R")
```

### 4.4 Attach VSCode to R Session:
```R
.vsc.attach()
```

---

## **5. Use `tmux` for Persistent Sessions**

1. Create a new `tmux` session:
   ```bash
   tmux new -s r_session
   ```

2. List all sessions:
   ```bash
   tmux ls
   ```

3. Reattach to a session:
   ```bash
   tmux attach -t r_session
   ```