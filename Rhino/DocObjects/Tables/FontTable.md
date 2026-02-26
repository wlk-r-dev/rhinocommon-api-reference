# FontTable

FontTable
FontTable class
Font tables store the list of fonts in a Rhino document. The FontTable is now just a wrapper around the DimStyles table.
The FontTable is now just a wrapper around the DimStyles table.

### Derived Classes:

Namespace: Rhino.DocObjects.Tables

## Properties (4)

Count
Number of fonts in the table.
CurrentIndex
At all times, there is a "current" font. Unless otherwise specified, new dimension objects are assigned to the current font. The current font is never deleted. Returns: Zero based font index of the current font.
Document
Document that owns this table.
Item
Gets the font at a position.

## Methods (3)

FindOrCreate(String face,Boolean bold,Boolean italic, DimensionStyle template_style)
Get a DimensionStyle with the specified characteristics
FindOrCreate(String face,Boolean bold,Boolean italic)
Get a DimensionStyle with the specified characteristics the settings other than face, bold and italic are copied from the current style
GetEnumerator()
