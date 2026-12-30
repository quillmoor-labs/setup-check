# Setup check

Run this before you start your exercise. Your clock isn't running yet, and you can run the check as often as you like.

```bash
./preflight
```

It works on macOS, Linux and Windows (inside WSL 2). Without the downloads, it takes under a minute. It ends with **You're ready**, or with a numbered list of things to fix.

**What it does**
- Looks for Git, Docker, Docker Compose and `make`.
- Checks for 16 GB of free disk space, 8 GB of memory for Docker, and a 64-bit chip.
- Checks that GitHub and the image registries can be reached.
- Downloads a shared set of common Docker images, so that you don't wait for them later. The same set serves every exercise, so expect several that you won't use.
- Starts one tiny container.

It sends no results to us or to anyone else. It's a short script, so read it first if you like.

**On Windows:** install WSL 2 by running `wsl --install` in PowerShell. Install Docker Desktop and turn on your distribution under Settings > Resources > WSL integration. Then run the check in the WSL terminal, from a folder inside WSL such as `~/setup`, not under `/mnt/c`.

## If your laptop is too small

If your laptop doesn't have enough memory or disk space, or your employer blocks the downloads, reply to your invitation and tell us before you start. Your clock isn't running yet, and it doesn't count against you.

## Still stuck?

Reply to your invitation and include what the check printed. Setup problems never count against you.
