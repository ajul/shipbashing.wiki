## Considerations

* I probably don't want to be creating a new Unity object for every quad I draw.

## Current strategy

* Render to texture whenever something changes.
    * Separate, disabled camera.
    * Call Render() manually.
    * Camera only sees the ship layer.
* Use low-level GL?
* Just display that texture.