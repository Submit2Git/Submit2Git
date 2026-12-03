# Submit2Git

Your LeetCode solutions, on GitHub, in one click.

Submit2Git is a browser extension that commits your LeetCode solution to your own GitHub repo with one click — no copy-paste, no terminal, no manual git commands.

## How it works

Solve a problem on leetcode.com, open the extension, and hit **Save & Commit**. Your code is saved under the right topic folder, named clearly — e.g. `Binary Search/LC-875 Koko Eating Bananas.py`.

## Features

- **One-click save** — no copy-paste, no IDE, no git commands
- **Manual, not auto-sync** — you choose which solutions (and which version) get saved; nothing syncs in the background
- **Auto-organized by topic** — 10 folders based on LeetCode tags: Dynamic Programming, Backtracking, Binary Search, Two Pointers & Sliding Window, Linked List, Trees, Graphs, Stack & Queue, Greedy & Sorting, Arrays & Strings
- **Clear feedback** — Saved (with commit link), Already up to date, or a clear error. No silent failures.
- **Secure sign-in** — connect GitHub once via OAuth. No token to copy, no server, token stays in your browser.

## How to Use

1. Install Submit2Git and pin it to your toolbar.
2. Solve a problem on leetcode.com.
3. Click the Submit2Git icon — the popup shows the problem, difficulty, language, and exactly where your solution will be saved.
4. **First time only — connect GitHub:** click **Connect GitHub**. The popup shows an 8-character code.
   > ⚠️ **Copy the code FIRST.** The moment you switch to GitHub, the extension popup closes and the code disappears. Copy it (or note it down), then open github.com/login/device, paste the code, and click **Authorize**. Come back to the extension and pick your repo — just once, it remembers it.
5. Click **Save & Commit**. Your solution is committed to the topic folder in your repo.
6. Save again anytime to update the file — if nothing changed, you'll see "Already up to date".

## Notes

- Works on leetcode.com (not leetcode.cn).
- Saves the code currently in your editor.
- Writes only to the repo you pick.
