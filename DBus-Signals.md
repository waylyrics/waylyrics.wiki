Object Path: `/io/github/waylyrics/Waylyrics`
Interface: `io.github.waylyrics.Waylyrics`

## Waylyrics emits

### NewLyricCache

- Return type: `(VARIANT:s,)`

Emitted on lyric cache updating

For example you can listen on this signal, to get new lyric path,

then run custom LLM-based translator for lyrics without an `tlyric`,

write lyric cache back and call `reload-lyric`

### LoadLyricCache

- Return type: `(VARIANT:s,)`

Emitted on lyric cache load in `fetch_lyric_cached`

`reload-lyric` will *NOT* emit this

## Waylyrics receives

> Remember to disable auto_connect to run waylyrics in passive mode!

### SetAboveLabel

- Argument type: `(string,)`

Example command:

```bash
gdbus emit --session \
    -o /io/github/waylyrics/Waylyrics \
    -s io.github.waylyrics.Waylyrics.SetAboveLabel \
    "hello world\nmulti-line-text-test"
```

### SetBelowLabel

- Argument type: `(string,)`

Example command:

```bash
gdbus emit --session \
    -o /io/github/waylyrics/Waylyrics \
    -s io.github.waylyrics.Waylyrics.SetBelowLabel \
    "hello world\nmulti-line-text-test"
```

## Example code

```python
import asyncio
from datetime import datetime
from enum import Enum
from functools import partial

from dbus_next.constants import MessageType
from dbus_next.message import Message
from dbus_next.aio import MessageBus
from dbus_next import Variant


class Position(Enum):
    ABOVE = "above"
    BELOW = "below"


async def init_bus() -> MessageBus:
    bus = await MessageBus().connect()
    return bus


async def benchmark(method_name: str, func):
    time = datetime.now()

    await func()

    once = (datetime.now() - time).total_seconds()

    times = int(1 / once)
    time = datetime.now()
    for _ in range(times):
        await func()
    us = int((datetime.now() - time).total_seconds() * 1000000) // times
    print(f"{method_name} cost: {us}μs, ~{int(1000000/us)}op/s")


async def set_label_signal(bus: MessageBus, position: Position, text: str):
    match position:
        case Position.ABOVE:
            signal_type = "SetAboveLabel"
        case Position.BELOW:
            signal_type = "SetBelowLabel"

    signal_msg = Message(
        destination="io.github.waylyrics.Waylyrics",
        message_type=MessageType.SIGNAL,
        interface="io.github.waylyrics.Waylyrics",
        path="/io/github/waylyrics/Waylyrics",
        member=signal_type,
        signature="s",
        body=[text],
    )
    await bus.send(signal_msg)


async def set_label(bus: MessageBus, position: Position, text: str):
    action_name = "set-label"
    parameters = Variant("as", [position.value, text])
    platform_data = {}

    msg = Message(
        destination="io.github.waylyrics.Waylyrics",
        path="/io/github/waylyrics/Waylyrics/window/1",
        interface="org.gtk.Actions",
        member="Activate",
        signature="sava{sv}",
        body=[action_name, [parameters], platform_data],
    )

    await bus.send(msg)


async def main():
    bus = await init_bus()
    await benchmark(
        method_name="method_call",
        func=partial(set_label, bus, Position.ABOVE, "你好，世界"),
    )
    await benchmark(
        method_name="signal",
        func=partial(set_label_signal, bus, Position.ABOVE, "Hello world"),
    )


if __name__ == "__main__":
    asyncio.run(main())
```