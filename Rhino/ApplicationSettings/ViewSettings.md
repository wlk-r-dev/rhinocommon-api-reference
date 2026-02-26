# ViewSettings

ViewSettings
ViewSettings class
Contains static methods and properties to control view settings.

### Derived Classes:

Namespace: Rhino.ApplicationSettings

## Constructors (1)

ViewSettings()
Initializes a new instance of the ViewSettings class

## Properties (22)

AlwaysPanParallelViews
Gets or sets the 'always pan parallel views' value.
If the view is not looking straight at the construction plane, then sets parallel viewports so they will not rotate.
AutoAdjustTargetDepth
Gets or sets the 'Auto adjust camera target after Pan and Zoom' value.
DefinedViewSetClippingPlanes
Gets or sets the 'Named views set clipping planes' value.
DefinedViewSetCPlane
Gets or sets the 'Named views set CPlane' value.
When true, restoring a named view causes the construction plane saved with that view to also restore.
DefinedViewSetDisplayMode
Gets or sets the 'Named views set display mode' value.
DefinedViewSetProjection
Gets or sets the 'Named views set projection' value.
When true, restoring a named view causes the viewport projection saved with the view to also restore.
LinkedViewports
Gets or sets the 'linked views' activated setting.
True enables real-time view synchronization. When a standard view is manipulated, the camera lens length of all parallel projection viewports are set to match the current viewport.
PanPlanParallelViewsWithControlShiftRMB
Gets or sets the 'Pan plan parallel views with Control+Shift+RMB' value.
PanReverseKeyboardAction
Gets or sets if panning with the keyboard is reversed.
false, then Rhino pans the camera in the direction of the arrow key you press. true, then Rhino pans the scene instead.
PanScreenFraction
Gets or sets the faction used as multiplier to pan the screen.
RotateCircleIncrement
Gets or sets the rotation increment.
When the user rotates a view with the keyboard, Rhino rotates the view in steps. The usual step is 1/60th of a circle, which equals six degrees.
RotateReverseKeyboard
Gets or sets the rotation direction.
If true, then Rhino rotates the camera around the scene, otherwise, rotates the scene itself.
RotateToView
Gets or sets the rotation reference.
If true, then the views rotates relative to the view axes; false, than relative to the world x, y, and z axes.
RotateViewAroundAutogumball
Gets or sets the 'Rotate view around auto gumball' value.
RotateViewAroundObjectAtMouseCursor
Gets or sets the 'Rotate view around object at mouse cursor' value.
SingleClickMaximize
Gets or sets the 'single-click maximize' value.
When true, maximizing a viewport needs a single click on the viewport title rather than a double-click.
ThreePointPerspectiveLensLength
Gets the three point perspective lens length. The default is 50mm.
TwoPointPerspectiveLensLength
Gets the two point perspective lens length. The default is 20mm.
ViewRotation
Gets or sets the view rotation value.
ZoomExtentsParallelViewBorder
Border amount to apply to parallel viewport during zoom extents
ZoomExtentsPerspectiveViewBorder
Border amount to apply to perspective viewport during zoom extents
ZoomScale
Gets or sets the step size for zooming with a wheeled mouse or the Page Up and Page Down keys.

## Methods (4)

GetCurrentState()
Gets the current settings.
GetDefaultState()
Gets the view factory settings.
RestoreDefaults()
Updates from the default setting state.
UpdateFromState(ViewSettingsState state)
Updates from a particular setting state.
