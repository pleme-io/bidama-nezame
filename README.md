# bidama-nezame

nezame (寝覚め): waking up — how a machine came back, read after the fact: the firmware's wake-up type, whether the watchdog reset the board, how long it was dark between boots, what the kernel left in pstore, the outage named from those (reboot, watchdog, power restored, a person at the button), and the bounds that keep its ledger and archive from growing

nezame (寝覚め): a blue bidama: waking up — how a machine came back, read after the fact

## Use

In a project's Bluefile:

```
source("bidama-nezame", "github:pleme-io/bidama-nezame", "bidamas")
```

Then run `blue lock .` and load it from a `.b` file:

```
use("nezame", ...)
```

## Develop

```
nix flake check
BLUE_PATH=bidamas blue test bidamas/nezame/nezame.b
```

`nix flake update blue` takes a new blue.

## History

Split from pleme-io/blue's `bidamas/nezame` with its history.
