A timing wheel is basically a circular array of buckets. Each bucket holds timers that expire around the same time.
```
                 current
                    ↓
        +----+----+----+----+----+
        | 58 | 59 |  0 |  1 |  2 |
        +----+----+----+----+----+
                    |
                    +-- timers checked now

Every second:
currentSlot = (currentSlot + 1) % wheelSize
```

```python
WHEEL_SIZE = 60
TICK = 1 second

buckets = array of 60 lists
currentSlot = 0

devices = map<deviceId, DeviceState>


function heartbeat(deviceId):

    state = devices.getOrCreate(deviceId)

    state.generation++
    state.lastSeen = now()
    state.deadline = now() + 30 seconds
    state.status = ONLINE

    addTimer(
        deviceId,
        state.deadline,
        state.generation
    )


function addTimer(deviceId, deadline, generation):

    remaining = deadline - now()

    ticks = max(
        1,
        ceil(remaining / TICK)
    )

    slot =
        (currentSlot + ticks) mod WHEEL_SIZE

    buckets[slot].add(
        Timer(
            deviceId,
            deadline,
            generation
        )
    )


function timerLoop():
    every TICK:
        currentSlot = (currentSlot + 1) mod WHEEL_SIZE
        expiredBucket = buckets[currentSlot]
        buckets[currentSlot] = empty list

        for timer in expiredBucket:
            state = devices[timer.deviceId]

            // Timer was superseded by newer heartbeat
            if state.generation != timer.generation:
                continue

            if now() >= timer.deadline:
                state.status = OFFLINE
                emitOfflineEvent(timer.deviceId)
            else:
                // Necessary if wheel wrapped around
                addTimer(timer.deviceId, timer.deadline, timer.generation)
```