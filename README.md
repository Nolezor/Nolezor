<h1 align="center">🔭 Lorenzo Paonni <sup>⌁ Nolezor</sup></h1>

<p align="center">
  <strong>Software engineer · Adaptive optics · Rome, Italy</strong><br>
  <a href="https://www.oa-roma.inaf.it/">INAF · Rome Astronomical Observatory</a> &nbsp; / &nbsp; Sapienza University of Rome
</p>

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-142433?style=for-the-badge&amp;logo=python&amp;logoColor=FFD866">
  <img alt="Qt" src="https://img.shields.io/badge/Qt-142433?style=for-the-badge&amp;logo=qt&amp;logoColor=65E89A">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-142433?style=for-the-badge&amp;logo=linux&amp;logoColor=FFFFFF">
  <img alt="Raspberry Pi" src="https://img.shields.io/badge/Raspberry_Pi-142433?style=for-the-badge&amp;logo=raspberrypi&amp;logoColor=FF719A">
</p>

I write software for people who need to know **exactly where a piece of glass is**. At INAF, I build control interfaces for adaptive optics experiments. After hours, I’m learning photography with a Nikon D200. Same obsession, different optics.

## What happens when you click <kbd>Move</kbd>?

In [**YAThorLib**](https://github.com/Nolezor/YAThorLib), my async Python library for Thorlabs hardware, a single line of Python starts a conversation over a Linux serial port.

```mermaid
sequenceDiagram
    participant App as Python app
    participant Lib as YAThorLib
    participant Motor as KDC101 controller
    App->>Lib: Request a move
    Lib->>Motor: Send APT command
    alt Completion arrives in time
        Motor-->>Lib: Move completed
        Lib-->>App: Return
    else No reply before deadline
        Lib->>Lib: Close serial connection
        Lib-->>App: Raise timeout
    end
```

<details>
<summary><strong>Quick quiz ⟶ The request timed out. Has the motor stopped?</strong></summary>

**You can’t tell from the timeout.** The controller may still be driving the stage.

The APT protocol has no transaction IDs. If a reply arrives late, it could be mistaken for the answer to the next request. That’s why YAThorLib closes the connection after a sent request times out. Stopping the motor takes a separate command.

[Read the implementation notes ↗](https://github.com/Nolezor/YAThorLib#device-apis)

</details>

<details>
<summary><strong>Peek at the Python ⟶ Read a position without moving the stage</strong></summary>

```python
import asyncio
from yathorlib import Connection, device

async def main():
    async with await Connection.open_serial("/dev/ttyUSB0") as connection:
        motor = device(connection, "KDC101")
        print(await motor.position())  # Raw device units, not millimetres

asyncio.run(main())
```

I’ve tested the library with two KDC101 controllers and an MTS100/M-Z8 stage. [Check hardware coverage ↗](https://github.com/Nolezor/YAThorLib/blob/main/docs/support.md)

</details>

## Side quests

| The itch | What I built |
| :--- | :--- |
| 🎓 “Did the physics department post anything new?” | [**News Didattica**](https://github.com/Nolezor/NewsDidattica_Sapienza) sends new Sapienza notices straight to Telegram. |
| 🧱 “I need more chunks for this ReplayMod shot.” | [**BetterViewDistance**](https://github.com/Nolezor/BetterViewDistance-Paper) lets one player see farther without changing the whole server’s view distance. My first plugin. |
| 📖 “Why is this scan two pages wide?” | [**PDFUtils**](https://github.com/Nolezor/PDFUtils) splits each spread into two pages. |

[More Minecraft plugins ↗](https://github.com/Nolezor/Nolezor/blob/main/mcPlugins.md)

---

<p align="center">
  <a href="https://t.me/nolezor"><strong>Telegram ↗</strong></a> &nbsp; · &nbsp; Discord <code>@nolezor</code>
</p>

<details>
<summary>Where did <code>Nolezor</code> come from?</summary>

```python
>>> "".join("Lorenzo"[i] for i in [4, 1, 0, 3, 5, 6, 2]).capitalize()
'Nolezor'
```

</details>
