# Player Control

Cutscenes usually need to take the player out of the loop. The system provides three global flags and a `ModPlayer` that enforces one of them.

| Flag | Enforced by the framework? | Set with |
|---|---|---|
| `Cutscene.DisableInputs` | **Yes**, `CutsceneInputPlayer` | `ControlsOFF()` / `ControlsON()` |
| `Cutscene.NoFallDamage` | No, flag only | `FallDamageOFF()` / `FallDamageON()` |
| `Cutscene.IsPlayerVisible` | No, flag only | `InvisON()` / `InvisOFF()` |

## CutsceneInputPlayer

`public sealed class CutsceneInputPlayer : ModPlayer`

In `SetControls()`, when `Cutscene.DisableInputs` is true **and** the player is the local player (`Player.whoAmI == Main.myPlayer`), it sets all of these to `false`:

```
controlLeft  controlRight  controlUp  controlDown
controlJump  controlUseItem  controlUseTile  controlThrow
controlHook  controlMount  controlQuickHeal  controlQuickMana
```

Things to know:

- It is **not automatic**: nothing turns `DisableInputs` on for you. Call `ControlsOFF()` in `OnCutsceneStart`. (The Eye example intentionally leaves the player free to move.)
- `End()` always calls `ControlsON()`, so inputs are restored on finish, skip, or forced end.
- Inventory hotkeys, chat and mouse UI are handled by the HUD layers being hidden, not by this class.
- Anything that moves the player outside of controls (knockback, platforms, mounts) is not blocked. Pair with `FreezePlayer()` or `SetPlayerPosition()` for a rigid hold.

```csharp
protected override void OnCutsceneStart()  => ControlsOFF();
protected override void OnCutsceneUpdate(GameTime t) => FreezePlayer();   // optional hard hold
```

## Consuming the flags

`NoFallDamage` and `IsPlayerVisible` are plain statics. Wire them into your own `ModPlayer`:

```csharp
public class CutsceneFlagsPlayer : ModPlayer
{
    public override bool ImmuneTo(PlayerDeathReason damageSource, int cooldownCounter, bool dodgeable)
        => Cutscene.NoFallDamage && damageSource.SourceOtherIndex == 0;   // 0 = fall damage

    public override void HideDrawLayers(PlayerDrawSet drawInfo)
    {
        if (!Cutscene.IsPlayerVisible && Player.whoAmI == Main.myPlayer)
            foreach (var layer in PlayerDrawLayerLoader.Layers)   // hide everything
                layer.Hide();
    }
}
```

*(Illustrative sample, adapt to your tModLoader version. It isn't part of the system.)*

## Cleanup checklist

`End()` only restores input. In `OnCutsceneEnd`, reset anything else you changed:

```csharp
protected override void OnCutsceneEnd()
{
    InvisOFF();
    FallDamageON();
    CameraSystem.UnlockCamera();
    CameraSystem.ReturnCamera(60);
    ZoomHandler.SetZoomAnimation(Main.GameZoomTarget, 60);
}
```
