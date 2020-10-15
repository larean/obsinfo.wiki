# Description
A Pole-Zero [[filter|Class Filter]]. Every digital filter can be specified by its poles and zeros (together with a gain factor). Poles and zeros give useful insights into a filter's response. For a more detailed discussion, [click here](https://ccrma.stanford.edu/~jos/filters/Pole_Zero_Analysis_I.html).

# Corresponding StationXML structure
Subattribute Polezero of attribute Stage.

# Superclass
[[Filter|Class Filter]]

# Subclasses
* Analog

# Attributes
<html><table>
<thead>
<tr><td>Name</td><td>Type</td><td>Required</td><td>Default</td><td>Equivalent StationXML attribute</td></tr><td>Remarks</td>
</thead>
<tbody>
<tr><td>Transfer Function Type</td><td>List of Values: LAPLACE (RADIANS/S), LAPLACE(HERTZ), DIGITAL (Z-TRANFORM)</td><td>N</td><td>LAPLACE (RADIANS/SECOND)</td><td><a href=http://docs.fdsn.org/projects/stationxml/en/latest/reference.html#poleszeros>PzTransferFunctionType</a></td></tr>
<tr><td>Poles</td><td>Number</td><td>Y</td></tr>
<tr><td>Zeros</td><td>Number</td><td>Y</td></tr>
<tr><td>Normalization Frequency (in Hz)</td><td>Number</td><td>N</td></tr>
<tr><td>Normalization Factor</td><td>Number</td><td>N</td></tr>
</tbody>
</table></html>

# Methods
* Calculate Normalization Factor

# Nomenclature
## In YAML and JSON file formats
## In Python

# Example
