# Unlock Phone
## Version 1.000
### Author: Arnaud Cassone © Artcraft Visuals

>[CKSW](https://github.com/CraftKontrol/CKSW-Wiki/wiki/) > [Phone Actions](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview#2-phone-actions-12-nodes) > [Unlock Phone](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Unlock-Phone-Node)

Wakes and unlocks the device screen.

The Unlock Phone node wakes the device from sleep state and unlocks the screen, making it ready for automation. This is typically the first action in workflows that run on scheduled or remote triggers, ensuring the device is awake and interactive before app operations begin. The node handles both wake-up and unlock gestures automatically.

**Key characteristics:**
- Wakes device from sleep/standby
- Unlocks screen with swipe gesture
- Configurable swipe direction and timing
- Essential for scheduled/automated workflow starts
- Handles locked and sleeping states

**How it works:**
1. Unlock Phone node receives execution flow
2. Sends power button press via ADB (wakes screen)
3. Waits brief moment for wake animation
4. Performs swipe-up gesture if enabled
5. Screen becomes active and unlocked
6. Device ready for app interaction
7. Execution continues

**Parameters:**
- **swipe_up**: Perform upward swipe to unlock (default: true)
- **wait_after**: Wait time after unlock in seconds (default: 1.0)

**Device requirements:**
- **No lock screen security** (no PIN, password, pattern)
- OR **Smart Lock enabled** (trusted device/location)
- OR device already unlocked (node safely handles this)

**When to use:**
- Start of scheduled workflows
- Remote-triggered automation
- After device has been idle/sleeping
- Workflows that might run at any time
- Before Open App in full automation sequences

**Security considerations:**

**Testing/Development:**
- Disable lock screen security temporarily
- Settings → Security → Screen Lock → None

**Production:**
Use Smart Lock for security + automation:
1. Settings → Security → Smart Lock
2. Enable "Trusted devices" (Bluetooth connected)
3. OR "Trusted places" (home location)
4. Device stays unlocked when conditions met
5. Locks automatically when conditions lost

**Smart Lock options:**
- **Trusted devices**: Bluetooth device connected (headphones, watch)
- **Trusted places**: GPS location (home, office)
- **On-body detection**: While device is being carried
- **Trusted face**: Face recognition (less secure)
- **Trusted voice**: "OK Google" detection

**Best practices:**
- Always first node after Start in scheduled workflows
- Use Smart Lock instead of no security
- Add Wait(1-2s) after unlock
- Test with device in actual sleep state
- Handle cases where device is already unlocked

**Timing:**
- Wake animation: ~300ms
- Swipe gesture: ~200ms
- Lock screen dismiss: ~500ms
- Total: ~1 second
- Add wait_after for UI stability

**Common patterns:**
```
Start → Unlock Phone → Wait(1s) → 
Open App('com.zhiliaoapp.musically') → Wait(3s) →
[workflow actions] →
Exit App → End
```

Complete scheduled workflow: wake, open, automate, close.

```
Condition(hour >= 22 OR hour <= 6) →
    TRUE: Log('Nighttime, skipping') → End →
    FALSE: Unlock Phone → [daytime workflow] →
```

Time-aware automation that only runs during specified hours.

## Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `swipe_up` | Boolean | `true` | Swipe up to unlock |
| `wait_after` | Float | `1.0` | Wait time after unlock |


## Input Ports

| Port | Type | Description |
|------|------|-------------|
| Execute In | Execute | Receives execution flow |


## Output Ports

| Port | Type | Description |
|------|------|-------------|
| Execute Out | Execute | Continues after unlock |


## Usage Examples

### Example 1: Start Workflow

Ensure phone is awake before starting.

**Workflow:**
```
Start → Unlock Phone → Open App → [actions]
```



## Requirements

- Device must have **no PIN/password** or already unlocked
- Or use **Smart Lock** (Trusted devices/places)

## See Also

- [Node Editor](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Editor)
- [Node Categories Overview](https://github.com/CraftKontrol/CKSW-Wiki/wiki/Node-Categories-Overview)
