---
theme: default
version: 1.0
tags: [applescript, macos, automation, reference]
plugins: [com.thoughtasylum.callout]
---

# AppleScript Syntax Reference

Core language syntax and `tell application` idioms.

## Variables

```applescript
set x to 5                  -- assignment (no separate declaration keyword)
set y to "hello"
set myList to {1, 2, 3}
set myRecord to {name:"Ada", age:36}

global counter              -- declare a script-wide variable inside a handler
local tempName              -- declare a handler-local variable explicitly
```

AppleScript is dynamically typed — `set` both declares and assigns. Comments are `--` (line) or `(* ... *)` (block).

## Control flow

```applescript
if x > 5 then
    display dialog "big"
else if x = 5 then
    display dialog "exactly five"
else
    display dialog "small"
end if

repeat with i from 1 to 10
    log i
end repeat

repeat with item1 in myList  -- item1 is a reference; use "contents of item1" for the value
    log contents of item1
end repeat

repeat while x < 10
    set x to x + 1
end repeat

repeat until x = 0
    set x to x - 1
end repeat

repeat 3 times
    beep
end repeat
```

## Handlers (functions)

```applescript
on greet(personName)
    return "Hello, " & personName
end greet

greet("World")

-- Handlers can also take labelled parameters:
on rectArea given width:w, height:h
    return w * h
end rectArea

rectArea given width:4, height:5
```

## Lists and records

```applescript
set myList to {1, 2, "three", true}
item 1 of myList             -- 1-indexed
item -1 of myList             -- last item
count of myList
myList's first item
myList's last item

set myRecord to {name:"Ada", age:36}
name of myRecord              -- "Ada"
```

## Error handling

```applescript
try
    do shell script "exit 1"
on error errMsg number errNum
    display dialog "Failed: " & errMsg
end try
```

## Strings

```applescript
set a to "Hello" & " " & "World"   -- concatenation
count of characters of "Hello"
text 1 thru 3 of "Hello"           -- "Hel"
```

---

## `tell` blocks — talking to applications

```applescript
tell application "Finder"
    activate
    set myWindows to count of windows
end tell

tell application "TextEdit" to make new document
```

Everything inside a `tell application "X"` block both **compiles** against `X`'s scripting dictionary (so bare word commands like `activate` resolve) and, at runtime, **targets** `X` — sending it Apple events. That's the normal case, and it's what most automation needs.

## Common `tell application` idioms

```applescript
tell application "Finder"
    set desktopPath to (path to desktop as text)
    select every file of desktop
end tell

tell application "System Events"
    tell process "Safari"
        click menu item "New Window" of menu "File" of menu bar 1
    end tell
    keystroke "a" using {command down}
end tell

tell application "RefDeck"
    open card "/Users/me/Cards/cheatsheet.md" -- needs the full path
    get current card name
end tell
```

`System Events` is the usual bridge for GUI scripting (clicking menus, sending keystrokes) into apps that don't expose a rich dictionary of their own.

## `tell` vs. `using terms from`

```applescript
set appName to "Finder" -- only known when the script runs

using terms from application "Finder"
    -- compiles against Finder's dictionary/vocabulary...
    tell application appName
        -- ...but the events go to whichever app appName holds
        get name of every disk
    end tell
end using terms from
```

{callout type="note" title="Why this exists"}
`tell application "X"` does two things at once: it teaches the compiler `X`'s vocabulary, and it routes runtime Apple events to `X`. `using terms from application "X"` splits those apart — borrow the vocabulary for compilation without targeting `X`. Useful when the target is only known when the script runs, such as an app name held in a variable: the compiler cannot look up its dictionary, so you say which one to use.
{/callout}

## Notes

- AppleScript is case-insensitive for identifiers but preserves case in strings.
- `display dialog` and `display notification` are the quickest way to surface something to a human.
- `do shell script "..."` runs a shell command and returns its stdout as text.
- `osascript -e '...'` runs a one-line AppleScript from the command line.
