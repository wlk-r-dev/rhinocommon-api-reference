# StringParser

StringParser
StringParser class
Parse strings to numbers, distances and angles

### Derived Classes:

Namespace: Rhino.Input

## Constructors (1)

StringParser()
Initializes a new instance of the StringParser class

## Methods (6)

ParseAngleExpession(String expression,Int32 start_offset,Int32 expression_length, StringParserSettings parse_settings_in, AngleUnitSystem output_angle_unit_system,Double value_out, ref StringParserSettings parse_results, ref AngleUnitSystem parsed_unit_system)
ParseAngleExpressionDegrees(String expression,Double angle_degrees)
ParseAngleExpressionRadians(String expression,Double angle_radians)
ParseLengthExpession(String expression, StringParserSettings parse_settings_in, UnitSystem output_unit_system,Double value_out)
Parse a string for a length value. Expression can include complex expressions Simplest version of Length parsing
ParseLengthExpession(String expression,Int32 start_offset,Int32 expression_length, StringParserSettings parse_settings_in, UnitSystem output_unit_system,Double value_out, ref StringParserSettings parse_results, ref UnitSystem parsed_unit_system)
Parse a string for a length value. Expression can include complex expressions Most complex version of length parsing
ParseNumber(String expression,Int32 max_count, StringParserSettings settings_in, ref StringParserSettings settings_out,Double answer)
Parse a string expression to get a number
