==================================================================
Building a filter information file for different filters
==================================================================

As pointed out in the last section, all stages have an associated filter, even if we can't properly call it a filter, due to the ideosyncretic behavior of StationXML. Some of the normal filters are familiar:

* [[PolesZeros| Class PolesZeros]] - Any kind of digital filter specified by its poles and its zeros. Use this for Laplace transforms and IIR filters.

* [[FIR| Class FIR]] - Finite Input Response digital filter
* [[Coefficients| Class FCoefficientsR]] - A FIR expressed with coefficients of transfer function
* [[ResponseList| Class ResponseList]] - A digital filter with all responses expressed as frequency, amplitude and phase.

Others are not properly filters:

* [[AD_Conversion| Class ADConversion ]] - Analog to digital conversion stage
* [[ANALOG| Class Analog]] - gain only analog stage-
* [[DIGITAL| Class Digital]]  gain only digital stage
 
For more details on each one go to their corresponding Class pages. Here are some examples on how to express different filters (for examples of ANALOG and AD_Conversion, see last section).

PolesZeros
--------------

A PolesZeros digital filter (as defined in the field ``type``) specifies a transfer function type, a normalization factor and frequency, and the respective poles and zeros:

.. code-block:: yaml

 ---
 format_version: "0.108"
 revision: 
    date: "2017-11-30"
    authors: 
        -   $ref: "../../authors/Wayne_Crawford.author.yaml#author"
   
 filter:
    type: "PolesZeros"
    transfer_function_type: "LAPLACE (RADIANS/SECOND)"
    normalization_factor : 1
    normalization_frequency : 0
    zeros :
        -     [0.0,  0.0]
        -     [0.0,  0.0]
        -   [-72.5,  0.0]
        -  [-159.3,  0.0]
        -  [-251,    0.0]
        - [-3270.0,  0.0]
    poles :
        -    [-0.017699,    0.017604]
        -    [-0.017699,   -0.017604]
        -   [-85.3,         0.0]
        -  [-155.4,       210.8]
        -  [-155.4,      -210.8]
        -  [-713,           0]
        - [-1140,          -0]
        - [-4300,          -0]
        - [-5800,          -0]
        - [-4300,        4400]
        - [-4300,       -4400]
       
 notes:
    - poles et zeros d'un Trillium T240 no de serie 400+
    - d'apres le fichier Trillium240_UserGuide_15672R7.pdf de Nanometrics.

FIR
--------------

A FIR filter can be specified by a symmetry and a set of numerator coefficients of the transfer function. The symmetry specification permits to specify the filter without having to repeat values. But a FIR filter can also be specified by the numerator *and* denominator coefficients of the transfer function, in which case the type "Coefficients" is used. For more information, see the corresponding class. Finally, the specification can take the form of a list of responses, which uses the type "ResponseList". Again, this is straightforward. The syntax can be looked up in the corresponding class.


.. code-block:: yaml
   
 ---
 format_version: "0.108"
 revision: 
    date: "2017-11-30"
    authors: 
        -   $ref: "../../authors/Wayne_Crawford.author.yaml#author"

 filter:
    type: "FIR"
    symmetry: "NONE"
    coefficients:
        - 2.44141E-4
        - 0.00292969
        - 0.0161133
        - 0.0537109
        - 0.12085
        - 0.193359
        - 0.225586
        - 0.193359
        - 0.12085
        - 0.0537109
        - 0.0161133
        - 0.00292969
        - 2.44141E-4

==================
Conclusion
==================

This finishes our tutorial. For more detailed information please review the [[Class hierarchy|Class Network]] where attributes are described in detail and some optional attributes that were not discussed here for the sake of brevity are explained.

