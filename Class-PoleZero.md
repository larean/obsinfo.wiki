# Description
A Pole-Zero [[filter|Class Filter]]. Every digital filter can be specified by its poles and zeros (together with a gain factor). Poles and zeros give useful insights into a filter's response. For a more detailed discussion, [click here](https://ccrma.stanford.edu/~jos/filters/Pole_Zero_Analysis_I.html).

# Corresponding StationXML structure
None. Transformed into StationXML attribute Stage, subattribute Polezero by obsinfo

# Superclass
[[Filter|Class Filter]]

# Subclasses
* Analog

# Attributes
<html><table>
<thead>
<tr><td>Name</td><td>Type</td><td>Required</td></tr>
</thead>
<tr><td>Transfer Function Type</td><td>List of Values</td><td>Y</td></tr>
<tr><td>Poles</td><td>Number</td><td>Y</td></tr>
<tr><td>Zeros</td><td>Number</td><td>Y</td></tr>
<tr><td>Normalization Frequency (in Hz)</td><td>Number</td><td>Y</td></tr>
<tr><td>Normalization Factor</td><td>Number</td><td>Y</td></tr>
</table></html>

# Methods
* Calculate Normalization Factor

# Nomenclature
## In YAML and JSON file formats
## In Python

# Example
