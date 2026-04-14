# Command Line

---

## Goal:
- [ ] navigate files, dirs, permissions
- [ ] pipes, grep, awk, sed
- [ ] environment variables & PATH
- [ ] bash scripting basics (loops conditionals)
- [ ] SSH, scp, remote servers


Links: [Missing Semester MIT](https://missing.csail.mit.edu/), [Bash Scripting Tutorial YT freeCodeCamp.org](https://www.youtube.com/watch?v=tK9Oc6AEnR4), [Bash Scripting Tutorial freeCodeCamp.org](https://www.youtube.com/watch?v=tK9Oc6AEnR4), [Bash Scripting Tutorial for Beginners Linux Configs](https://linuxconfig.org/bash-scripting-tutorial-for-beginners), [Bash Tutorial](https://www.w3schools.com/bash/)

## Why This Matters
Most of the internet runs on Linux servers and the only way to talk to them is through a shell. Every developer, at some point, ends up staring at a blinking cursor with no mouse, no icons, no GUI (Graphical User Interface). 

---

## The difference between Terminal and Shell

They are not the same thing!

- The **terminal** is the application you open, the window on your screen. Think: *Terminal* on macOS, *Windows Terminal*, *GNOME Terminal* on Linux. It's just a canvas.
- The **shell** is the program *running inside* that terminal. It reads what you type, talks to your operating system, and sends back a response.

A useful analogy: the terminal is the browser window, the shell is the browser engine. You interact with the window, but the engine does the actual work.

## What is Bash?

Bash, short for **B**ourne **A**gain **SH**ell, is the most widely used shell in the world. It ships as the default on most Linux systems and was the default on macOS until 2019. When you see shell scripts in tutorials, open-source repos, or CI/CD (Continuous Integration/Continuous Delivery or Deployment) pipelines, they're almost always written in Bash.

The name is a nod to the original Unix shell, the **Bourne Shell (sh)**, written by Stephen Bourne in 1979. Bash is its modern, feature-rich successor, adding things like command history, tab completion, and proper scripting support.

> **Other shells:**
> - **zsh** — the current macOS default, very similar to Bash with some quality-of-life improvements
> - **fish** — beginner-friendly with smarter autocomplete out of the box
> - **sh** — the original; still used for maximum portability in scripts
>
> Any time an old tutorial or Stack Overflow answer references one of these, the commands will almost always work in Bash too.

---
