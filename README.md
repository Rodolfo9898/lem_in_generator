*This project has been created as part of the 42 curriculum by rperez-t.*

# lem_in_generator

## Description

The provided map generator of the lem-in project, with one small program in front of
it that picks the right binary for the machine. The generator exists once per operating
system on the intranet. Here the two are kept together, and `generator_OS` is the single
name to call, on Linux and on macOS alike.

| File | What it is |
|---|---|
| `generator_OS` | A `sh` script at the root. Detects the OS and runs the matching binary below |
| `sources/generator_Mac` | The generator for macOS, as downloaded from the intranet |
| `sources/generator_linux` | The generator for Linux, as downloaded from the intranet |

The generator prints a random ant farm on its standard output, in the format of the
subject (number of ants, rooms, links), and adds a comment with the number of lines its
own solver needs:

```
#Here is the number of lines required: 83
```

That number is the reference for the evaluation: a lem-in should print about as many
lines of moves, not many more.

## Instructions

### Requirements

- Linux or macOS on x86-64. Both binaries are x86-64, so on an Apple Silicon Mac the
  system runs it through Rosetta (`softwareupdate --install-rosetta` if it is missing),
  and an ARM Linux cannot run `generator_linux`.
- Nothing to build or install.

### Running

Clone the repository (or copy `generator_OS` and `sources/` together into a folder of your
lem-in: the script looks for the binaries in the `sources/` next to it), and pick a kind of
map:

| Option | The map |
|---|---|
| `--help` | Prints the list of options |
| `--flow-one` | Distinct paths, 1 ant |
| `--flow-ten` | Distinct paths, about 10 ants |
| `--flow-thousand` | Distinct paths, about 100 ants |
| `--big` | About 4000 rooms, to test the time complexity |
| `--big-superposition` | About 4000 rooms, with overlapping paths |

```sh
./generator_OS --big-superposition > big.map
grep 'lines required' big.map              # the reference
./lem-in < big.map | grep -c '^L'          # the lines of moves of your lem-in
```

Arguments, standard output and exit status are those of the binary: `generator_OS`
replaces itself with it (`exec`).

To call it from anywhere, link it to a folder of your `PATH`. The link is followed back
to the real files:

```sh
ln -s "$PWD/generator_OS" ~/.local/bin/generator_OS
```

### What `generator_OS` does

1. Finds its own folder, following links, so it works from any directory.
2. `uname -s` says `Darwin` or `Linux`, and that decides between `sources/generator_Mac` and
   `sources/generator_linux`. Any other system stops with a message.
3. Makes the binary executable if it is not: a download or a zip does not keep that.
4. On macOS, removes the `com.apple.quarantine` attribute from `sources/generator_Mac`. A
   program downloaded with a browser carries it, and macOS kills an unsigned one with it
   (`Killed: 9`, status 137) before it can print anything. This is the only thing the
   script changes, and only on files of this folder.
5. Runs the binary with your arguments.

### Testing a lem-in

Every kind of map a few times, with the time and the difference to the reference:

```sh
for opt in --flow-one --flow-ten --flow-thousand --big --big-superposition; do
    ./generator_OS $opt > test.map
    want=$(grep -m1 'lines required' test.map | grep -o '[0-9]*$')
    start=$(date +%s)
    got=$(./lem-in < test.map | grep -c '^L')
    echo "$opt: $got lines (reference $want), $(( $(date +%s) - start )) s"
done
```

The subject asks for a result "within a reasonable time, even in a case with 4000 rooms":
2 or 3 seconds is great, 9 is mediocre, 15 is too much. Run each option several times:
one lucky map proves nothing.

### Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `Killed: 9`, or status 137, on macOS | The quarantine attribute. `generator_OS` removes it; if you run `sources/generator_Mac` directly, `xattr -d com.apple.quarantine sources/generator_Mac` |
| `permission denied` on `generator_OS` | `chmod +x generator_OS` |
| `Bad CPU type in executable` on macOS | Rosetta is missing: `softwareupdate --install-rosetta` |
| `exec format error` on Linux | The machine is not x86-64 |
| `generator_OS: unsupported OS` | Only Linux and macOS have a binary |

## Resources

- The lem-in subject, chapter *Mandatory part*: the format of the maps, and the time
  limits for 4000 rooms.
- [`man uname`](https://man.archlinux.org/man/uname), [`man xattr`](https://man.archlinux.org/man/xattr) (macOS), [`man 3 exec`](https://man7.org/linux/man-pages/man3/exec.3.html)
- [Gatekeeper and the quarantine attribute](https://support.apple.com/guide/security/gatekeeper-and-runtime-protection-sec5599b66df/web)
