----------------------------------------------------------
Building instrument component files with response stages
----------------------------------------------------------

Sensor, preamplifier and datalogger are all instrument components. While InstrumentComponent is not a key in information files, it is a class in Python used to inherit attributes and methods to all three component classes. All instrument components share the same attributes and sensor and datalogger add one each on their own. Components in an instrument are always understood to come in the same order, and are processed in that order: first the sensor, then possibly a preamplifier, usually analog, and then the datalogger. This is important to understand how the whole of the response stages are implicitly ordered by *obsinfo*.

What characterizes all components is that they have an ordered list of response stages, along with different configuration definitions. The design principle here is that we can specify all regularly used configurations (and can always add more later) and the information files at the instrumentation or station levels will select one particular configuration. Configurations are usually labeled with a code  which specifies the sample rate or the gain; in general, the main characteristic that changes in a particular set of configurations. We present examples for both gain and sample rate.

Components can also specify an equipment vendor, model and serial number different from the one in instrumentation, as is the case in the examples below.

Dataloggers also have a delay_correction key that will be explained later. Sensors have in turn a seed_code attribute. Preamplifiers have no extra attributes. 

Sensor configuration definitions
-----------------------------------

This is a sensor configuration file with configuration definitions based on the submodel of a particular sensor which changed specifications starting with serial numbers 400 and upwards:

.. code-block:: yaml

 --
 format_version: "0.108"
 revision: 
    date: "2017-11-30"
    authors: 
        - {$ref: "../../authors/Wayne_Crawford.author.yaml#author"}
 sensor:
    equipment:
        model: "Trillium T240"
        type: "Broadband seismometer"
        description: "Trillium T240 seismometer, single-sided connection"
        manufacturer: "Nanometrics, Inc"
        vendor: "Nanometrics, Inc"
        
    seed_codes:
        band_base: "B"
        instrument: "H"
        orientation:
            "Z": {azimuth.deg: [0, 0],    dip.deg: [-90, 0]}
            "1": {azimuth.deg: [0, 180],  dip.deg: [0, 0]}
            "2": {azimuth.deg: [90, 180], dip.deg: [0, 0]}
            
    configuration_default: "SINGLE-SIDED_SN1-399"
    
    configuration_definitions:
        "SINGLE-SIDED_SN1-399" :
            equipment:
                description: "negative shorted to ground, serial numbers 1-399"
            response_stages:
                -$ref: "responses/Trillium_T240_SN1-399-singlesided_theoretical.stage.yaml#stage"
        "SINGLE-SIDED_SN400plus" :
            equipment:
                description: "negative shorted to ground, serial numbers 400+"
            response_stages:
                -$ref: "responses/Trillium_T240_SN400-singlesided_theoretical.stage.yaml#stage"
    
notes: 
    - "INSU-IPGP OBS park sphere sensor pairs are: Sphere01-133, Sphere02-132,"
    - "Sphere03-134, Sphere04-138, Sphere05-137, Sphere06-830, Sphere07-136,"
    - "Sphere08-829, Sphere09-826"

Preamplifier configuration definitions
-------------------------------------------

This is a preamplifier configuration file with configuration definitions based on gain:

.. code-block:: yaml

 ---
 format_version: "0.108"
 revision: 
    date: "2017-11-30"
    authors: 
        -   $ref: "../../authors/Wayne_Crawford.author.yaml#author"
        
 preamplifier:
    equipment:
        model: "BBOBS-GAIN"
        type: "Analog gain card"
        description: "INSU BBOBS gain card"
        manufacturer: "SIO or IPGP"
        vendor: ~
        
    configuration_default: "1x"
 
    configuration_definitions:
        "0.225x":
            config_description: "0.225x gain"
            response_stages:
                - $ref: "responses/INSU_BBOBS_gain0.225_theoretical.stage.yaml#stage"
        "1x":
            config_description: "1x gain"
            response_stages:
                - $ref: "responses/INSU_BBOBS_gain1.0_theoretical.stage.yaml#stage"

Datalogger configuration definitions
---------------------------------------

This is a datalogger configuration file with configuration definitions based on sample rate:

.. code-block:: yaml

 ---
 format_version: "0.108"
 revision: 
    date: "2019-12-20"
    authors: 
        - $ref: '../../authors/Wayne_Crawford.author.yaml#author'
 notes: 
    - "Delay correction is hard-coded to 29 samples in LCHEAPO software"
    
 datalogger:
    equipment:
        model: "CS5321/22"
        type: "delta-sigma A/D converter + digital filter"
        description: "CS5321/22 delta-sigma A/D converter + FIR digital filter"
        manufacturer: "Cirrus Logic"
        vendor: "various"
    configuration_default: "125 sps"

    configuration_definitions:
        "62.5sps":
            config_description: "62.5 sps"
            sample_rate: 62.5
            delay_correction: 0.464
            response_stages:
                - $ref: "responses/CS5321_FIR1.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR3.stage.yaml#stage"
        "125sps":
            config_description: "125 sps"
            sample_rate: 125
            delay_correction: 0.232
            response_stages:
                - $ref: "responses/CS5321_FIR1.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR3.stage.yaml#stage"
        "250sps":
            config_description: "250 sps"
            sample_rate: 250
            delay_correction: 0.116
            response_stages:
                - $ref: "responses/CS5321_FIR1.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR3.stage.yaml#stage"
        "500sps":
            config_description: "500 sps"
            sample_rate: 500
            delay_correction: 0.058
            response_stages:
                - $ref: "responses/CS5321_FIR1.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR3.stage.yaml#stage"
        "1000sps":
            config_description: "1000 sps"
            sample_rate: 1000
            delay_correction: 0.029
            response_stages:
                - $ref: "responses/CS5321_FIR1.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR2.stage.yaml#stage"
                - $ref: "responses/CS5322_FIR3.stage.yaml#stage"

As can be seen, configuration definitions labels are flexible and can suit any purpose imagined by the user. The best practice is to keep them short, explicit and consistent among different selectable configurations in the same group.

Sensor and datalogger attributes
---------------------------------------

* seed_codes in sensors is an attribute which characterizes a sensor by its FSDN-defined code, as explained `here `

* delay_correction
