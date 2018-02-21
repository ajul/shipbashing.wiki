* [[Rendering strategy]]

## Component

### Major 

Major components include turrets, masts, funnels, cranes, catapults. They consist of a fixed-height cap and a variable-height base (e.g. a barbette).

* Total length (float). The amount of horizontal space the component takes up if *not* superfiring.
* Base length (float). The amount of horizontal space the component takes up if superfiring. Also represents the horizontal space taken up in the hull.
* Superfiring clearance (float). How much higher this item has to be than the component in front when superfiring.
* Cap height (float). How high the cap extends above the top of the base.
* Top mount length (float). How long an item can be accommodated on top.

### Minor

Minor components include secondary/AA guns, hull-mounted torpedo launchers, boats, radars, rangefinders.

* Length (float).
* Height (float).
* Placement. Top versus side.

## Placement

The size of a placement depends on the size of the major component placed there.

* Type. Determines what sort of component will be placed here.
* Priority (int). Lower numbers will be activated first. Ties are broken randomly. 0-priority items will always be placed.
* Facing (fore/aft).
* Superfiring (int). Determines whether the component is looking over the component in front of it. This may increase its height (by extending the base) and/or cause it to take up less horizontal space.
* Superstructure level. Assumed to be continuous with the item in front or back. Gaps can be made using "spacer" placements.
* Minimum length.
* Flexible length. Any excess remaining length will be distributed among all active placements with a flexible length.