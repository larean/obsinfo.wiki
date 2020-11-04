===============
 Description
===============

An [[Instrument|Class Instrument]] in *obsinfo* is broken down into three components: a [[Sensor|Class Sensor]], an optional [[Preamplifier|Class Preamplifier]] and a [[Datalogger|Class Datalogger]]. All of them are subclasses of this class, with some specialized attributes.

The class InstrumentComponents does not appear explicitly in YANL or JASON files but it's part of the object model.

---------------------
Python class:
---------------------

InstrumentComponents

---------------------
 YAML / JSON label:
---------------------

*None*

------------------------------------------
Corresponding StationXML structure
------------------------------------------

*None*

 There are structures in StationXML for [[Sensor|Class Sensor]], [[Preamplifier|Class Preamplifier]] and [[Datalogger|Class Datalogger]]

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

* [[Sensor|Class Sensor]]
* [[Preamplifier|Class Preamplifier]] 
* [[Datalogger|Class Datalogger]]


-----------------------------------------
Relationships
-----------------------------------------

* Nests one or several [[ResponseStages|Class ResponseStages]]
* Is part of an [[Instrument|Class Instrument]]


==============================
Attributes
==============================


==============================
Methods
==============================

*None*
 
==============================
JSON schema
==============================

==============================
Example
==============================