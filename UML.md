# UML Class Diagrams

## Profile and device identity

Covers US 01.07.03, 01.08.01, 01.09.01, 01.10.01, and 01.11.01 (Person 1).

![Profile and device identity UML class diagram](images/uml/profile_identity.png)

**Notation**
- Hollow triangle: extends (the Firebase classes implement the repository interfaces).
- Open arrow: one-way navigability.
- Filled diamond: composition (the owner creates and owns the part).
- Hollow diamond: aggregation.
- Numbers at each end are multiplicities.
- Each class has three compartments: name, then attributes and constructor parameters, then methods. `+` is public and `-` is private.
