Each weapon can have a design of its own. It is kept by the weapon's world
model, so it shows on the same weapon in any game, for everyone.

## Start designing

Hold the weapon in the game first. Open the [Advanced editor](Advanced-editor).
The preview holds it too.

![Pointing at the weapon, then double-clicking it](images/weapon-enter.gif)

1. Point at the weapon. It glows softly.
2. Double-click it. The view turns to its side, and the title reads **Editing:**
   and the weapon's name.
3. To leave, press **Back to player**, or double-click the player.

![Weapon mode, with each control numbered](images/weapon-panel.png)

1. The **title** names the weapon. **Back to player** is beside it.
2. The **back and forward arrows** undo and redo.
3. The **shop icon (Workshop)** lists designs shared for this weapon. Its
   tooltip counts them.
4. The **note and pencil** saves a draft.
5. The **round arrow** (Reset weapon) takes this weapon's design off.
6. **Code** opens the whole design as a script. See
   [Scripting](Scripting#weapon-designs).
7. The groups: **Finish**, **Skin**, **Stickers**, **Props**, **Parts**,
   **Effects**, **Share** and **Drafts**. Each folds away.

Press **Apply** to wear it.

## Pick a finish and tint

Open **Finish**.

- **Finish**: Its own, Gold, Silver, Chrome, Copper, Bronze, Gloss, Clay or
  Matte black.
- **Tint** colors the weapon.

## Paint a skin

Open **Skin**. A skin is painted over the weapon from every side.

![Patterns and moving colors on a weapon](images/weapon-skins.png)

**Pattern** is None, Stripes, Camo, Checker, Gradient, Carbon fibre or Repeated
shape. It has **First color**, **Second color**, **Size**, **Turned**,
**Scrolls** and **Spins**.

**Moving color** is one of:

- None
- Rainbow flowing along it
- Clan tag rain, Clan tag cycle (wipe) or Clan tag scanner
- Pulse
- Glow
- Sheen sweeping over it
- Colors going round

It has **Speed**, **Bands along it** (for the clan tag ones) and its colors.
**Add color** adds one, up to 8, and **Game colors** puts back the game's five.

**Write your own** opens the moving color as a script. **Edit script** opens
yours again, and **Stock** lets it go. See [Scripting](Scripting#weapon-skins).

Under a skin or stickers, the weapon keeps its own surface unless a finish takes
its place.

## Add stickers

Open **Stickers**. A weapon takes up to 8.

1. Pick from **Add a sticker**: a picture, a standard shape, or your own shape
   or sticker.
2. Click its row to select it.
3. Move it with the gizmo (G, R, S), or the numbers below.

- **Color**, **Moving color** and **Size**.
- **Printed on** keeps **As the sticker is**, or takes another finish.
- **Scrape** goes from 0 (new) to 1 (worn away in patches). It looks the same on
  every machine.
- **White die-cut border** adds a border.
- **Pressed on, tilted** and **Pressed on, turned** change the side it is
  pressed from.

A sticker sits flush on the first surface it meets. It wraps over a curve at its
own size rather than stretching. It never lands on a hand holding the weapon.

## Add props

Open **Props**. A weapon takes up to 8, from the 88 stock props.

1. Press **Add a prop**.
2. Type in **Search props** if you like.
3. Click a prop.
4. Move it with the gizmo, or with **Forward / back**, **Left / right**, **Up /
   down** and **Size**.

A prop's longest side stays within **16 units**, and it stays inside the
weapon's bounds grown by **8 units**. Bigger models are scaled down to fit. The
only exception is a prop that replaces a larger part, which may be as long as
the part.

## Change the weapon's parts

Parts are what the weapon's model lets show or hide: its magazine, a rail, the
sights. Point at a part on the preview and it is outlined.

![The right-click menu on a weapon's part](images/weapon-parts-menu.png)

Right-click a part on the preview:

1. **Replace with prop**: a prop takes its place, sized to it, and the part
   hides.
2. **Attach to this part**: a prop goes on it and follows it.
3. **Hide part**, or **Show part** once hidden.

Under **Parts** on the panel, the same choices are the **check mark**, the **two
arrows** and the **paperclip**. A weapon can hide up to 16 parts.

A prop on a part follows it through every animation. A can in place of a
magazine comes out and goes back in on a reload.

![A can replacing the magazine, through a reload](images/weapon-reload.gif)

Right-click a prop or sticker for Edit, Duplicate, First-person nudge and
Remove.

## Add effects and tracers

Open **Effects**. A weapon takes up to 4, with 8 layers between them.

1. Pick from **Add an effect**. **Bullet tracer**, **Muzzle flash**, **Impact
   sparks** and **Blade trail** come first. Every other preset is listed as
   "(from the weapon)", and comes from the weapon instead of your body.
2. Click its row.
3. Choose **When**: Always, On shooting or swinging, On a shot or swing hitting,
   On reloading, On drawing it, On putting it away, or While held.
4. Drag **Color**, **Size**, **Amount** and **Speed**.

![Tracer, muzzle flash and impact sparks](images/weapon-tracers.png)

Each machine works out each shot for itself: one trace from the weapon's muzzle
along where you aim, passing through the shooter. Nothing more is sent. Tracers
**follow your aim, not the bullet's spread**, because other machines can't know
the spread. Players far away or out of view skip the trace. A swing reaches 72
units.

## First person

Your first-person weapon wears the design too.

![The design in first person](images/weapon-first-person.png)

- Its **skin** always shows.
- Its **props, stickers and effects** show while **Show weapon effects in first
  person** is on, on the [View Model](Models#pick-your-first-person-arms) page.
  Effects come from its muzzle at half size, so none covers your view.
- Effects on your body never show in first person.

The first-person weapon is a different model. Props and stickers are mapped onto
it by their muzzles and sizes. If a prop sits wrong, select it and open **First
person** in **Props**. **Nudge forward**, **Nudge left**, **Nudge up** and
**Nudge turn** move it there alone.

## Share and keep designs

- **Share this design**, under **Share**, publishes it for this weapon. The icon
  beside it copies its code.
- The **note and pencil** saves a draft. Drafts are listed under **Drafts**. A
  draft for another weapon says to hold that weapon first.
- The **shop icon** opens the designs shared for this weapon. **All weapons**
  lists every weapon, then each one's designs. See [Workshop](Workshop).

## Limits

| What | Most |
|---|---|
| Stickers on a weapon | 8 |
| Props on a weapon | 8 |
| A prop's longest side | 16 units (or the part it replaces, if longer) |
| How far a prop reaches past the weapon | 8 units |
| First-person nudge | 4 units, 45 degrees |
| Hidden parts | 16 |
| Effects on a weapon | 4, with 8 layers between them |
| Weapons with a design, in one look | 16 |

A tampered look can't get past these. They are checked on the host and on every
machine.

The host can switch off **Players can customize weapons**, **Weapon props** and
**Weapon effects**. Nothing is deleted. Players' weapons show as they come, or
without the props or effects, and it all comes back when turned on.
