---
name: t3-freet
description: Choose a linked workstation, delegate remote work, or build and test Flutter across Ubuntu and macOS in T3 Code, in any language.
---

# Working across machines

`ubuntu-10` is the desktop of Yegor and `ubuntu-20` that of Vadim: work on the operator's own desktop or Mac. Servers run services and are not build workers. The machines, their network and how to reach them are described in `~/dev/yegor/fleet`, its `incus/README.md` for the desktops. Discover actual links with `t3_environment_links`: SSH reachability is not T3 pairing, and the Environments list of T3 Desktop is separate from the links that agents delegate through. Leave healthy links in place.

Projects live under `~/dev/<owner>/<repo>`: `~/dev/intuitio` holds the shared product repos, `~/dev/yegor-usoltsev/dotfiles` owns chezmoi, global agent rules and skills for both operators. Use SSH for shell, builds and sync, or RDP from a Mac for an interactive Ubuntu desktop. Use the configured SSH aliases rather than guessing addresses.

**Flutter from Ubuntu:** Run Android builds and tests locally with the project's mise tasks. For iOS, use the operator's linked Mac. When delegation is requested, use `delegate_task` with the Mac's environment and project; assign one owner per host and check, with the revision and expected result. Reuse a completed build when its inputs are unchanged unless the check requires the exact commit. A remote checkout does not contain local edits: use the same commit or sync the scoped patch to a separate checkout. Don't switch branches under another agent.

For a simulator, prefer the T3 Device panel: `device_list` → `device_open` with its host and device IDs → use the returned command for interactions and `device_screenshot` for evidence. Shut down virtual devices you started once no active check needs them. For build-only work, SSH to the Mac is also sufficient. Read remote results with `t3_thread_read` on the matching environment; report the host, revision and test outcome.
