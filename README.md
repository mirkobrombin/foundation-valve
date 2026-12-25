# valve

A channel that tells its sender when values were taken, for Foundation programs.

A task that reads a connection must answer the other side in time, even when nobody takes what it brings. With a plain channel it
would hang in `send`. With a valve it counts:

- `New` makes a `Valve` with room for a number of values.
- `Into` takes the values. Sending never waits while no more than `Room` values are on their way.
- `Taken` gives one `true` for each value that the reader has taken. It fits into a `select`, next to everything else that the
  task waits for. It ends when the reader is gone.
- `Out` gives the values to the reader, in order.

When there is no room, the task stops reading its connection, and the other side slows down.

## Use

```
dependency valve ^0.1.0 registry foundation
```

```foundation
import valve

// Brings numbers for ever, and still does something every second.
task bring($into Sender<u64>, $taken Receiver<bool>, room usize) void {
    var number u64 = 0
    var held usize = 0
    while true {
        while held < room {
            const sent = into.send(number)
            sent else {
                return
            }
            number += 1
            held += 1
        }
        select {
            const one = taken.receive(): {
                held -= 1
            }
            timeout 1.seconds: {
                print("still here")
            }
            else error: {
                return
            }
        }
    }
}

fn main() i32 {
    const valve.Valve { Room Into Taken Out Passing } = valve.New<u64>(16)
    const bringing = spawn bring($Into, $Taken, Room)
    const reading = spawn read($Out)
    $reading.wait()
    $bringing.wait()
    $Passing.wait()
    0
}

task read($out Receiver<u64>) void {
    var left = 100
    while left > 0 {
        const received = out.receive()
        const number = received else {
            return
        }
        left -= 1
    }
}
```

## License

MIT OR Apache-2.0.
