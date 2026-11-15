# Event System: Extending the Bus

Back to [Event System](Event-System).

## A. Add a listener (most common)

A listener is any `ModPlayer` that wants to see every event.

1. Give it a method: `public void OnGameEvent(in GameEvent evt)`.
2. Add one line to `EventSystem.BroadcastEvent`:
   ```csharp
   evt.Player.GetModPlayer<MyListenerPlayer>()?.OnGameEvent(evt);
   ```
3. Inside, check `evt.Type` first, then read only the fields that type fills (see the [reference](Event-System-GameEvent-Reference)).

If the listener only cares about one event type, filter early. [Acts](Experiential-System-Acts) go further and bucket themselves by event type up front so unrelated events cost nothing.

## B. Add a new event type from an existing hook

Example: raising an event when a player respawns.

1. **Enum.** Add `Respawn` to `GameEventType` in `GameEvent.cs`. Append at the end to avoid shifting existing values.
2. **Fields.** If the event needs data no existing field carries, add a field to `GameEvent`. Prefer reusing existing ones.
3. **Factory.** Add `GameEvent.Respawn(Player player)` that sets `Type`, `Player` and `Amount`.
4. **Raiser.** In the right class in `EventHandlers.cs`, add a delegate, a `static event`, and invoke it from the tModLoader hook:
   ```csharp
   public delegate void RespawnHandler(Player player);
   public static event RespawnHandler PlayerRespawned;

   public override void OnRespawn() => PlayerRespawned?.Invoke(Player);
   ```
5. **Bus.** In `EventSystem`:
   - add a handler that builds the `GameEvent` and calls `BroadcastEvent`
   - subscribe it in `SubscribeToEvents()` **and unsubscribe it in `UnsubscribeFromEvents()`**
6. **Logging (optional).** Add a case to `EventLog.Describe` so it shows up with a useful message.
7. **Acts (optional).** If acts should be able to match it, extend `DataAct.IdOf` so it knows which content id the event carries. See [Acts](Experiential-System-Acts).

## C. Add an event with no vanilla hook

When vanilla offers nothing to subscribe to, use an On-hook detour in `EventSystem`, following the housing check as the model:

- install in `Load()`, remove in `Unload()`
- call `orig` first so vanilla behavior is untouched
- build and broadcast the event afterward
- if you touch shared static state, snapshot and restore it (see `HousingScratch`)
- debounce if the hook can fire many times per frame

## Checklist

- [ ] Enum value added
- [ ] Factory method added
- [ ] Raiser fires the static event
- [ ] Handler subscribed **and** unsubscribed
- [ ] `EventLog.Describe` case (optional)
- [ ] Verified with `DebugMode` on that exactly one line appears per action
