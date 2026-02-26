# CursorTooltipSettings

CursorTooltipSettings
CursorTooltipSettings class
Cursor tooltips place information at the cursor location. Note: Turning on cursor tooltips turns off object snap cursors.

### Derived Classes:

Namespace: Rhino.ApplicationSettings

## Constructors (1)

CursorTooltipSettings()
Initializes a new instance of the CursorTooltipSettings class

## Properties (11)

AutoSuppress
Attempts to display only the most useful tooltip.
BackgroundColor
Tooltip background color.
CommandPromptPane
Displays the current command prompt.
DistancePane
Displays the distance from the last picked point.
EnableGumballToolTips
Turns on/off gumball tooltips
Offset
The x and y distances in pixels from the cursor location to the tooltip.
OsnapPane
Displays the current object snap selection.
PointPane
Displays the current construction plane coordinates.
RelativePointPane
Displays the relative construction plane coordinates and angle from the last picked point.
TextColor
Tooltip text color.
TooltipsEnabled
Turns on/off cursor tooltips.

## Methods (2)

GetCurrentState()
Gets the current settings.
GetDefaultState()
Gets the cursor tooltip factory settings.
