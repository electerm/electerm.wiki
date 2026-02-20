# AI‑Generated Bookmark Guide

> **⚠️  IMPORTANT SECURITY NOTICE**  
> The AI feature sends the user‑provided description to a third‑party AI API (OpenAI, Claude, etc.).  
> *Never* include real passwords, private keys, or any other sensitive credential in the description.  
> The data travels over the internet and could be logged by the AI provider.

## How to use

1. Click **“Create Bookmark by AI”** on the *New Bookmark* screen.  
2. In the textarea, type a natural‑language description, e.g.:

   ```text
   SSH to 192.168.0.10 as admin, enable X11, forward remote port 5900 to local 5900,
   start in /home/admin, use the ssh‑agent, and add a tunnel 127.0.0.1:8080 → remote 10.0.0.5:80.
   ```

3. Press **Generate**.  
4. A modal appears with the **pretty‑printed JSON**.  
   * You can edit the JSON directly (syntax‑highlighted editor).  
   * Use the **Copy** button to paste it elsewhere.  
   * Use the **Download** button to save a `*.json` file.  
5. Click **Confirm**.  

   * If the AI returned **one** bookmark, it will be saved immediately.  
   * If the AI returned **multiple** bookmarks, all of them will be created in batch (no extra dialogs).

## Validation & Corrections

- The AI may generate fields that are typos or unsupported values.  
- **Always review the generated JSON** before confirming.  
- You can fix any mistake in the editor (e.g., change a port number, remove a stray comma).  

## Frequently asked questions

| Question | Answer |
|----------|--------|
| *Can I generate a password with the AI?* | No. Never include passwords. Use the password field after the bookmark is created. |
| *What if the AI returns invalid JSON?* | The editor will show the raw text; you can manually correct it before confirming. |
| *Can I generate SSH *connection hopping* rules?* | Yes – the schema now supports `connectionHoppings`. Include phrases like “jump through `gateway.example.com` then to `target.example.com`”. |
| *Is there a limit on the number of bookmarks I can generate?* | The UI will batch‑create any number, but extremely large arrays may hit API limits or UI performance constraints. |

---  

**Remember:** The AI is a convenience tool, not a replacement for careful configuration. Double‑check everything before you start a session.
