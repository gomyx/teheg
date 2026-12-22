# teheg

Port conflict diagnosis tool: teheg tells you which process holds an address, why your server cannot bind it, and what would free it.

## The message everyone has seen

`EADDRINUSE` says that a port is taken and nothing about by whom. The culprit may be a forgotten development server, a container publishing the same number, a system service that claimed it at boot, or no process at all, only a closed connection still waiting out its timer.

## Usage

```sh
teheg 8080
```

```
tcp 0.0.0.0:8080   held by node (pid 4411)
  started   2 h 14 min ago from ~/work/old-dashboard
  parent    zsh (pid 3920), terminal tab still open
  free it   kill 4411
```

With no argument it lists every listening socket with its owner, sorted by port.

## Cases it distinguishes

- **Another process listening.** Shown with its working folder, which usually identifies the project at a glance.
- **A published container port.** The proxy process is translated into the container name and the command that stops it.
- **TIME_WAIT remnants.** No owner exists. Your server should set `SO_REUSEADDR`, or you can wait about a minute.
- **Wildcard against specific address.** Something bound to `127.0.0.1` can block a later bind to `0.0.0.0`.
- **Privileged range.** Ports under 1024 need extra rights on most systems, which produces a different error that is easy to misread.
- **Reserved ranges.** Some hosts set aside blocks of ports that no program may take, though nothing appears to listen.

## Install

One C file. `cc -O2 -o teheg teheg.c` on Linux, where it reads `/proc`, or on macOS, where it uses the process information library. Without elevated rights you see only your own processes, and other holders appear as `unknown, try sudo`.

## Flags

| Flag | Meaning |
|---|---|
| `--udp` | look at datagram sockets |
| `--wait 10` | block until the port is free, for up to ten seconds |
| `--kill` | stop the holder after confirmation |
| `--suggest` | print the next unused port above the one asked for |

`--wait` is useful in restart scripts, replacing the fixed `sleep 3` that is too short on a loaded machine and wasteful otherwise.

## Exit status

0 if the port is free, 1 if something holds it, 2 if the holder could not be determined.

## Cautions

`--kill` sends a polite termination signal and reports if the process ignores it. It never escalates by itself, because a database stopped abruptly may need recovery on its next start. A supervisor can also restart the holder immediately, in which case teheg names the supervisor and you should stop the service through it. Sockets inside another network namespace are invisible unless you run the tool in that namespace.

## Finding the real parent

A process that keeps coming back usually has a manager behind it. teheg walks up the ancestry until it meets a shell, a service manager or a container runtime, and prints the whole line. Editors are a frequent surprise here: a debugging session left open in another window can hold a port for days while every visible terminal looks empty. When the holder was started by a service manager, the suggested command names the service and not the process id.
