===============
 Description
===============

This class has no correlate in StationXML, but it is used for important documentation purposes in *obsinfo*, and thus is included as a comment in StationXML. It documents the addition or subtraction of leap seconds to the signal data, and any kind of clock drift. As is well known, OBS equipment does not have a GPS connection and its clock must be manually synchronized. 

---------------------
Python class:
---------------------

Processing

---------------------
 YAML / JSON label:
---------------------

processing

------------------------------------------
Corresponding StationXML structure
------------------------------------------

*None*
  XXXX What about ClockDrift????

==============================
Object Hierarchy
==============================

-----------------------------------------
Superclass
-----------------------------------------

*None*

-----------------------------------------
Subclasses
-----------------------------------------

*None*

-----------------------------------------
Relationships
-----------------------------------------

* Is element of [[Network|Class Network]]
* Is composed of [[LeapSecond|Class LeapSecond]]
* Is composed of [[LinearDrift|Class LeLinearDriftapSecond]]



==============================
Attributes
==============================

.. _Filter: https://github.com/larean/obsinfo/wiki/Class-Filter/
.. _name: http://docs.fdsn.org/projects/stationxml/en/latest/reference.html#fir

======================== ================================== ============ ================= ================================== =============================================================
        **Name**                   **Type**                 **Required**    **Default**    **Equivalent StationXML**            **Remarks**
------------------------ ---------------------------------- ------------ ----------------- ---------------------------------- -------------------------------------------------------------
  name                      string                                N           *None*         e.g. FIR. `name`_                   In StationXML this attribute is at the filter (PZ, Coeff, FIR, etc.) level.
------------------------ ---------------------------------- ------------ ----------------- ---------------------------------- -------------------------------------------------------------
description               string                                  N           *None*        e.g. FIR. `Description`_             In StationXML this attribute is in the filter (PolesZeros, Coefficients, FIR, etc.) 
    
======================== ================================== ============ ================= ================================== =============================================================


==============================
Methods
==============================

*None*
 
==============================
JSON schema
==============================

`</larean/obsinfo/blob/V0.108/obsinfo/data/schemas/network.schema.json>`_

`</larean/obsinfo/blob/master/obsinfo/data/schemas/definitions.schema.json>`_

==============================
Example
==============================

Network information file `</larean/obsinfo/blob/V0.108/obsinfo/_examples/Information_Files/instrumentation/dataloggers/responses/CS5321_FIR3.stage.yaml>`_ . 

.. code-block:: yaml

 ---
 format_version: "0.108"
 revision: 
    date: "2017-11-30"
    authors: 
        -   $ref: "../../authors/Wayne_Crawford.author.yaml#author"

 notes: ["From CS5322_Filter.pdf"]
 stage:
    decimation_factor : 2
    gain :         {value: 1, frequency: 0}
    input_units :  { name : "counts", description: "Digital Counts"}

    description : "DECIMATION - CS5322 FIR3 (linear phase)" 
    filter: 
        $ref: "FIR/CirrusLogic_CS5322_FIR3.filter.yaml#filter"
    extras:
        DBIRD_response_type : "THEORETICAL" 

==================
Class Navigation
==================

[[Class ResponseStages]] \<\=\=\> [[Class Filter]]

           