# CS3SY26_ProjectProposal by Aline Teresa Mendoza from CS Unit of PSHS


## Project Proposal Template:
### Project Title or Name of the Application	: Isotime
### Section			   	      : 9-Sodium
### Group Members			    : 
1. Dizon, Catrice Daniele D.
2. Bautista, Aubrey Rexie Angel D.
3. Chu, Diorella Ingrid L.
### Date (Proposal Date)  : Dec 22, 2026
### Project Description:

The application quickly computes dozens of rock samples' ages using a consistent, structured system. It addresses the problem of the likelihood of errors and tedious process from manually calculating entire datasets of measurements.

**System Components and Features**

Classes

- Sample: Stores the information of the sample the student inputs, or the info of any sample they choose from the archive.
- MeteoriteSample: Inherits from Sample and adds extraterrestrial characteristics.
- RockSample: Inherits from Sample and adds geological characteristics.
- StellarData: Stores physical parameters of stars for non-radiometric age/lifetime estimation.
- DatingMethod: Contains all the formulas and commands regarding the sample.
- RadiometricDating: Computes estimated ages for Sample objects (RockSample, MeteoriteSample).
- StellarDating: Estimates stellar main-sequence lifespan/age from StellarData attributes.
- DatingResult: Coordinates calculations across multiple subjects and maintains an organized list of computed results.
- DatingManager: Turns each calculation outcome into a self-contained record for clean display, comparison, and future file export.

Attributes and Methods

- Sample
- name, parent_ratio, isotope
- `__init__` (), get_name(), get_parent_ratio(), get_isotope(), set_parent_ratio(ratio), get_info()

MeteoriteSample
- meteorite_type, discovery_location, classification
- `__init__` (...), get_info()

RockSample
- rock_type, origin
- `__init__` (...), get_info()

StellarData
- name, stellar_mass, luminosity, temperature
- `__init__` (...), validate_positive(value, label), get_name(), get_stellar_mass(), get_luminosity(), get_temperature(), get_info()

<<abstract>> DatingMethod
- No attributes
- calculate_age(subject), get_method_info()

RadiometricDating
- half_life
- `__init__`(half_life), calculate_age(subject), get_method_info()

StellarDating
- No attributes
- `__init__` (), calculate_age(subject), get_method_info()

DatingResult
- subject: Sample / StellarData, method: DatingMethod, estimated_age
- `__init__`(...), display_result()

DatingManager
- results: list[DatingResult]
- `__init__`(), process_subject(...), display_all_results()

Interaction Between Classes

- RockSample and MeteoriteSample inherit from Sample to reuse core isotope data while adding geological/astronomical characteristics.
- RadiometricDating and StellarDating extend DatingMethod to provide specific calculation rules.
- RadiometricDating depends on Sample (and its subclasses) to read parent_ratio via get_parent_ratio().
- StellarDating depends on StellarData to read stellar parameters via its getters.
- DatingManager accepts any subject paired with any DatingMethod inside process_subject(), calls calculate_age(), constructs a DatingResult, and stores it inside results.

Target users

Scientists determining absolute ages for different meteor samples, as well as high school STEM students (or curious/bored people). Relative dating only tells them whether a rock is older or younger than another, but radiometric dating, a kind of absolute dating, that gives a specific age or range. While this method cannot be reliable alone, it helps provide a basis for cross-checking—which ultimately improves accuracy in certain aspects.

Class Diagram

<img width="1280" height="900" alt="image" src="https://github.com/user-attachments/assets/b2018daf-aad9-4ecf-aa08-c60b731f1c2b" />


### Goals:

We aim for this project to grow from a classroom-level calculator to a larger-scaled learning platform for Earth Science and Chemistry-inclined learners. The application will be updated with an expanded meteorite archive, higher-capacity batch processing for larger datasets, and an improved user interface.

- Objective 1: Implement the Sample, MeteoriteSample, RockSample classes with validated attributes, getter/setter validation, and a starter meteorite archive.
- Objective 2: Implement DatingMethod  and RadiometricDating to automate radiometric age calculations and generation of decay curves.
- Objective 3: Implement DatingManager and DatingResult to structure sample storage and batch-processing methods for larger datasets.
- Objective 4: Implement StellarData and StellarDating as extensions to DatingMethod; build a user-friendly interface that allows future updates without rewriting the foundational code logic.

[Click here for Rubrics and Sample projects](https://docs.google.com/document/d/1xKd1CqK6DcNWS2_oJPBNtY5n3I3Hqiw8FY3W295Iqfk/edit?usp=sharing)
