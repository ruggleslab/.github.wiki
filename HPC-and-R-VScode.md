## **Setting Up R in VSCode**

**Author:** Paul

**Date:** 11/27/24

## **Description**  

This guide explains how to set up and use R in VSCode while connecting to an HPC environment.


---

### **1. Prerequisites**

Install the **R VScode** extension in VSCode: https://code.visualstudio.com/docs/languages/r

---

### 2. R extension Settings:

**Update R terminal settings:**

<img width="536" alt="Screenshot 2024-11-27 at 1 27 07 PM" src="https://github.com/user-attachments/assets/2cdc980d-cb8c-4374-978d-e554489b79c5">

**Define R path:** 

Update the path directly in the R extension settings. Make sure you are editing the settings for your remote VSCode instance, as shown at the top of the screenshot:

<img width="1155" alt="Screenshot 2024-11-27 at 1 23 58 PM" src="https://github.com/user-attachments/assets/a5bd5fde-5049-4c27-ada6-4817ebff85cc">

Alternatively, update the `.vscode/settings.json` file:

```json
{
    "r.rterm.linux": "/path/to/R",
    "r.lsp.path": "/path/to/R"
}
```


### 3. Link Your `.Rprofile`:

Add the following lines to `.Rprofile`:

```R
Sys.setenv(TERM_PROGRAM = "vscode")
source("/path/to/your/.vscode-R/init.R")
```

### 4. Activate your Conda environment and start R::

```bash
conda activate r_env
R
```

### _Optional 5. Attach VSCode to R Session:_
```R
.vsc.attach()
```

---

## 6.Tips

** Use `tmux` for Persistent Sessions: **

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
