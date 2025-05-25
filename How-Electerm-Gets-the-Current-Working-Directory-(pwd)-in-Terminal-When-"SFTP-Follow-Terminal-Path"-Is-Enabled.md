# How Electerm Gets the Current Working Directory (pwd) in Terminal When "SFTP Follow Terminal Path" Is Enabled

## Overview

When you enable the **"SFTP follow terminal path"** feature in Electerm, the application tries to keep your SFTP and terminal sessions synchronized. Specifically, when you change directories in your terminal (e.g., with `cd`), Electerm will also update the SFTP panel to reflect your current working directory (pwd). This enhances your workflow by always showing you the files in the directory you're working in.

However, to achieve this synchronization, Electerm needs to detect the current directory from your terminal session. This process can sometimes add extra commands to your terminal history, which may look unusual if you're not expecting them. This guide explains how Electerm retrieves the current working directory and why you may see "strange" history entries as a result.

## How Electerm Retrieves the Current Directory

When "SFTP follow terminal path" is enabled:

1. **Command Injection**  
   After each command you run in the terminal, Electerm automatically sends an additional command to the shell to print the current working directory.  
   - Typically, it sends `pwd; echo __electerm_pwd_end__`, where `__electerm_pwd_end__` is a special marker.

2. **Output Parsing**  
   Electerm watches the terminal output for this marker. When it sees the marker, it knows the preceding line is the result of `pwd`, which is your current directory.

3. **SFTP Panel Update**  
   Once the directory is detected, Electerm synchronizes the SFTP panel to match it, ensuring your file view is always up to date with your terminal location.

## Why Extra Commands Appear in Terminal History

Because Electerm sends commands like `pwd; echo __electerm_pwd_end__` automatically:

- These commands are executed as if you typed them.
- They may appear in your shell history (e.g., if you run `history` or check `.bash_history`/`.zsh_history`).
- You might see lines like:  
  ```
  pwd; echo __electerm_pwd_end__
  ```
- These are normal and part of how Electerm keeps the SFTP and terminal paths in sync.

## Can I Disable This?

Yes!  
If you do not want these extra commands in your history, you can turn off "SFTP follow terminal path" in Electerm’s settings. The SFTP panel will then stay fixed and not follow the terminal directory.

## Summary

- **"SFTP follow terminal path"** injects commands like `pwd; echo __electerm_pwd_end__` to detect your current directory.
- These commands may appear in your terminal history.
- This is expected behavior and ensures your SFTP and terminal views are synchronized.
- You can disable this feature if you prefer a cleaner terminal history.
