# Description
A Pole-Zero [[filter|Class Filter]]. Every digital filter can be specified by its poles and zeros (together with a gain factor). Poles and zeros give useful insights into a filter's response. For a more detailed discussion, [click here](https://ccrma.stanford.edu/~jos/filters/Pole_Zero_Analysis_I.html).

## Python class:
* PolesZeros

## YAML / JSON label:
* PolesZeros

## Corresponding StationXML structure
No direct correspondence. Mapped into subattribute <**[PolesZeros](http://docs.fdsn.org/projects/stationxml/en/latest/reference.html#poleszeros)**> of attribute <**[Stage](http://docs.fdsn.org/projects/stationxml/en/latest/reference.html#stage)**>.

# Object Hierarchy

## Superclass
[[Filter|Class Filter]]

## Subclasses
* [[Analog|Class Analog]]

## Relationships
* Is nested in [[Stage|Class Stage]]

# Attributes
<html><table>
<thead>
<tr><td>Name</td><td>Type</td><td>Required</td><td>Default</td><td>Equivalent StationXML attribute</td><td>Remarks</td></tr>
</thead>
<tbody>
<tr><td>transfer_function_type</td><td>List of Values: <br/>LAPLACE (RADIANS/SECOND), <br/>LAPLACE (HERTZ), <br/>DIGITAL (Z-TRANFORM)</td><td>N</td><td>LAPLACE (RADIANS/SECOND)</td><td><a href=http://docs.fdsn.org/projects/stationxml/en/latest/reference.html#pztransferfunctiontype-required>PzTransferFunctionType</a></td><td><a href=https://ccrma.stanford.edu/~jos/filters/Transfer_Function_Analysis.html>More info concerning transfer functions...</td></tr>
<tr><td>zeros</td><td>List of numbers</td><td>Y</td><td>None</td><td><a href=http://docs.fdsn.org/projects/stationxml/en/latest/reference.html#Zero>Zero</a><td></td></tr>
<tr><td>poles</td><td>List of numbers</td><td>Y</td><td>None</td><td><a href=http://docs.fdsn.org/projects/stationxml/en/latest/reference.html#Pole>Pole</a></td><td></td></tr>
<tr><td>normalization_frequency</td><td>Number</td><td>N</td><td>None</td><td><a href=http://docs.fdsn.org/projects/stationxml/en/latest/reference.html#normalizationfrequency-required>NormalizationFrequency</a></td><td>In Hz</td></tr>
<tr><td>normalization_factor</td><td>Number</td><td>N</td><td>Calculated for Laplace</td><td><a href=http://docs.fdsn.org/projects/stationxml/en/latest/reference.html#normalizationfactor-required>NormalizationFactor</a></td><td>Frequency at which the NormalizationFactor is valid. This should be the same for all stages and within the passband, if any.</td></tr>
</tbody>
</table></html>

# Methods
* calculate_normalization_factor

        Calculate the normalization factor for give poles-zeros

        The norm factor A0 is calculated such that
                           sequence_product_over_n(s - zero_n)
                A0 * abs(------------------------------------------) === 1
                           sequence_product_over_m(s - pole_m)
        for s_f=i*2pi*f if the transfer function is in radians
                i*f     if the transfer function is in Hertz
 
# JSON schema

# Example
