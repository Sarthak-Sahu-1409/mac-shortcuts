<div align="center">

# ⌨️ Mac Shortcuts for Developers

**Start with these 23: 10 for debugging and reading code in IntelliJ IDEA, 13 for the terminal.**

[![IntelliJ IDEA: 10 shortcuts](https://img.shields.io/badge/IntelliJ_IDEA-10_shortcuts-FE2857?style=for-the-badge&logo=intellijidea&logoColor=white)](#intellij-idea)
[![Terminal: 13 shortcuts](https://img.shields.io/badge/Terminal-13_shortcuts-1A7F37?style=for-the-badge&logo=gnometerminal&logoColor=white)](#terminal)

</div>

## Read the symbols

| <kbd>⌘</kbd> | <kbd>⌥</kbd> | <kbd>⌃</kbd> | <kbd>⇧</kbd> | <kbd>fn</kbd> |
| :---: | :---: | :---: | :---: | :---: |
| Command | Option | Control | Shift | Function or Globe |

Hold the symbol keys and tap the last key. For example, <kbd>⌃</kbd>&nbsp;<kbd>A</kbd> means hold Control and tap A.

## IntelliJ IDEA

Pause the program, walk through it line by line, and look at the real values.

> [!IMPORTANT]
> On Apple keyboards, the F keys control brightness, media and sound by default, so hold <kbd>fn</kbd> as well: <kbd>fn</kbd>&nbsp;<kbd>F8</kbd>.
>
> To use them without <kbd>fn</kbd>, open **System Settings → Keyboard → Keyboard Shortcuts → Function Keys** and turn on **Use F1, F2, etc. keys as standard function keys**.

| # | Keys&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | What it does | When to use it |
| :---: | :--- | :--- | :--- |
| 1 | <kbd>⌘</kbd>&nbsp;<kbd>F8</kbd> | **Toggle a breakpoint** | Mark the line where the program should pause |
| 2 | <kbd>⌃</kbd>&nbsp;<kbd>D</kbd> | **Start debugging** | Run the selected configuration in debug mode |
| 3 | <kbd>F8</kbd> | **Step over** | Run this line and stop at the next one |
| 4 | <kbd>F7</kbd> | **Step into** | Go inside the method called on this line |
| 5 | <kbd>⇧</kbd>&nbsp;<kbd>F8</kbd> | **Step out** | Finish this method and return to its caller |
| 6 | <kbd>⌥</kbd>&nbsp;<kbd>F9</kbd> | **Run to cursor** | Skip ahead to the line your cursor is on |
| 7 | <kbd>⌥</kbd>&nbsp;<kbd>F8</kbd> | **Evaluate expression** | Check a value or try out code while paused |
| 8 | <kbd>⌥</kbd>&nbsp;<kbd>⌘</kbd>&nbsp;<kbd>R</kbd> | **Resume** | Keep running until the next breakpoint |
| 9 | <kbd>⌘</kbd>&nbsp;<kbd>B</kbd> | **Go to declaration** | See the definition. Press <kbd>⌘</kbd>&nbsp;<kbd>[</kbd> to go back |
| 10 | <kbd>⌥</kbd>&nbsp;<kbd>⌘</kbd>&nbsp;<kbd>B</kbd> | **Go to implementation** | Jump from an interface to the code behind it |

### Use them to read unfamiliar code

1. Put the cursor on the first line you want to understand and press <kbd>⌘</kbd>&nbsp;<kbd>F8</kbd>.
2. Press <kbd>⌃</kbd>&nbsp;<kbd>D</kbd> to start debugging. The program pauses when it reaches that line.
3. Press <kbd>F8</kbd> to move one line at a time. Press <kbd>F7</kbd> to go inside a method and <kbd>⇧</kbd>&nbsp;<kbd>F8</kbd> to come back out.
4. Press <kbd>⌥</kbd>&nbsp;<kbd>F8</kbd> to check a value.
5. Press <kbd>⌥</kbd>&nbsp;<kbd>⌘</kbd>&nbsp;<kbd>R</kbd> to run on to the next breakpoint.

> [!TIP]
> Forgot a shortcut? Press <kbd>⇧</kbd> twice and type what you want to do, such as "evaluate expression". IntelliJ IDEA shows the matching action with its shortcut.

## Terminal

Fix commands faster and control what's running. Most of these use <kbd>⌃</kbd> Control, not <kbd>⌘</kbd> Command.

| # | Keys&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; | What it does | When to use it |
| :---: | :--- | :--- | :--- |
| 1 | <kbd>⌃</kbd>&nbsp;<kbd>A</kbd> | **Jump to the start** | Fix the beginning of a long command |
| 2 | <kbd>⌃</kbd>&nbsp;<kbd>E</kbd> | **Jump to the end** | Carry on typing after a fix |
| 3 | <kbd>⌥</kbd>&nbsp;<kbd>Click</kbd> | **Move the cursor** | Go straight to the spot you click |
| 4 | <kbd>⌃</kbd>&nbsp;<kbd>W</kbd> | **Delete a word** | Remove the word before the cursor |
| 5 | <kbd>⌃</kbd>&nbsp;<kbd>U</kbd> | **Clear the line** | Drop the command and start again |
| 6 | <kbd>⌃</kbd>&nbsp;<kbd>K</kbd> | **Delete to the end** | Remove everything after the cursor |
| 7 | <kbd>⌃</kbd>&nbsp;<kbd>Y</kbd> | **Paste it back** | Restore what <kbd>⌃</kbd>&nbsp;<kbd>W</kbd>, <kbd>U</kbd> or <kbd>K</kbd> removed |
| 8 | <kbd>⌃</kbd>&nbsp;<kbd>R</kbd> | **Search history** | Find an old command by typing part of it |
| 9 | `sudo !!` | **Rerun with sudo** | Type this after a "permission denied" error |
| 10 | <kbd>⌃</kbd>&nbsp;<kbd>L</kbd> | **Clear the screen** | Tidy up without losing the line you're typing |
| 11 | <kbd>⌃</kbd>&nbsp;<kbd>C</kbd> | **Stop the program** | Cancel a command that is stuck or too slow |
| 12 | <kbd>⌃</kbd>&nbsp;<kbd>Z</kbd> | **Pause the program** | Type `fg` to carry on where it left off |
| 13 | <kbd>⌃</kbd>&nbsp;<kbd>D</kbd> | **Log out** | Close the session when the line is empty |

---

<div align="center">
<sub>These are the default shortcuts in IntelliJ IDEA's macOS keymap and in the Mac terminal.<br>See the full lists from <a href="https://www.jetbrains.com/help/idea/reference-keymap-mac-default.html">JetBrains</a> and <a href="https://support.apple.com/guide/terminal/trmlshtcts/mac">Apple</a>.</sub>
</div>
