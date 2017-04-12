# Components

Unless noted otherwise, everything below can be altered dynamically at runtime and/or generated.

## Entity

* Contains a set of **Attributes** and **Interactions**
* Can be polled to perform an **Interaction**
* Each poll, evaluates which **Interaction** to perform with which target(s) via a scoring function
* Reacts to and observes other **Interactions** by triggering **Effects**

### Notes

* The abstract scoring method `Score(interaction, targets)` returns a `float`--the **Interaction** and target combo with the highest score is performed in `Poll()`
* _Possible_ targets are determined via the `GetTargets(interaction)` method
* The overridable `GetReaction(interaction, host)` and `GetObservation(interaction, host, targets)` should evaluate their return values (**Effects** to perform) based on the relative difference between self, host, and target **Attributes**--by default, they return every **Effect** in the **Class**

## Attribute
* Unique definition of a particular value
* **Attribute** _archetypes_ describe how to instantiate and maintain a particular **Attribute**
* An archetype contains a function describing its initial value, as well as a descriptor of how to access and modify its internal state
* **Attribute** _instances_ are tied to a specific **Entity**

### Notes

* Attribute state is currently represented as a `float`
* The initial value function can _e.g._ return a constant or a random value from a distribution
* The framework contains a concrete extension, `NormalizedAttribute`, which limits the internal state to (0, 1)

## Interaction

* Every interaction has one host **Entity** and zero or more target **Entities**
* Self interaction = host-only, zero targets
* Triggers reactions on host and target(s)
* Triggers observations on observers

### Notes

* Observers are determined via the `GetObservers(host, targets)` method, which returns every **Entity** in the **Universe** by default

## Effect

* Result of reaction or observation
* Triggers a number of **Modifiers**

### Modifier

* Offsets a particular **Attribute** by a specific offset value

## Class

* Set of attributes, interactions, and effects
* Entities can subscribe to a **Class**

### Notes

* Registers **Attributes** with a unique identifier
* Can have multiple **Classes**
* Inter-class operations will not break the system (_e.g._ if a particular target **Entity** does not have the **Attribute** specified in an **Effect**, nothing will happen)

## Universe

* Contains references to every Entity

### Notes

* Can have multiple **Universes**

# Flow

1. An **Entity** is polled
2. The **Entity** determines the **Interaction** to perform with which target **Entities**
3. The **Interaction** chosen triggers reactions on the host and target(s), and observations on the observers
4. Each reaction/observation is calculated at the **Entity** level, triggering a number of **Effects**
5. Each **Effect** modifies a number of attributes on the reacting/observing **Entity**

This certainly does not describe every possibility within a given implementation, just a general description of the core logic. The framework permits considerable modification, and is built to be extended to specific domains with unique subsystems.