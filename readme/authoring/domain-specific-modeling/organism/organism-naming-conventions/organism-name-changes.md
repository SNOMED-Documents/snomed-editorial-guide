---
layout:
  metadata:
    visible: false
---
# Organism name changes

Organism taxonomic names may change, often due to scientific advances. This may result in:

* Finding an organism in a particular taxonomic group (e.g. Genus) that is unrelated, on a molecular basis, to other members of the group.
* Reassessing the taxonomic group originally established, based on phenotypic characteristics.
* Proposing to reassign the organism to a different existing or new taxonomic group.

On a case by case basis, requests for name changes are based on the following use cases:

* The name of an organism changes. This scenario is also applicable when an organism name changes on multiple occasions over time.
  * Change the FSN for affected concepts, but not the concept ID, by creating a new FSN and description. Inactivate the old FSN with an inactivation value of _Outdated_.
  * Retain the old name as a synonym.
* A single species is reclassified as multiple species only where the original name is not kept, or where the original sense cannot be established \[See _External change in meaning in the Organism hierarchy_ below]. This scenario is applicable if the change in classification happens at a single point in time and is reflected as such in the authoritative resources.
  * Create the new concepts.
  * Inactivate the original concept as _ambiguous._
  * Set a _possibly equivalent to_ relationship between the old concept and the new concepts.
* Multiple species are reclassified as one only where the original name is not kept, or where the original sense cannot be established \[See _External change in meaning in the Organism hierarchy_ below]. This scenario is applicable if the change in classification happens at a single point in time and is reflected as such in the authoritative resources.
  * Create a new concept.
  * Inactivate the existing concepts as _outdated_ with _replaced by_ relationships to the new concept.

## External change in meaning in the Organism hierarchy

### Scope

This applies to the Organism hierarchy, which has no concept model, when an authoritative external source changes what a taxon name refers to, but keeps the name.  Examples are a taxon split, a merge, or a recircumscription.

### Principle

A concept keeps its original meaning.  Its FSN may be revised only when it is known which sense of the name the concept was used in, and the revised FSN states that sense more explicitly. The full membership of that sense does not need to be known.  Where it cannot be listed, the sensu lato pattern is used.

### Splits

1. Rename the existing concept to name the taxa it now covers, using the disjoint pattern, e.g., X and/or Y (organism).
2. Create a new concept with the plain name X (organism) for the current, narrower meaning.
3. Place X and Y as subtypes of the renamed concept, and redistribute their subtypes.
4. Move synonyms that apply only to the narrower taxon to the new concept.

### Merges and complex revisions

The disjoint pattern in Splits applies only to a clean split into two taxa, where the original meaning is exactly the combination of the successor taxa.  Other revisions are handled as follows:  in each case the existing concept keeps its original meaning, and its FSN is revised only to state that meaning.

#### Merge

An authority merges taxon Y into taxon X and keeps the name X. The existing concept for X now refers to less than the current taxon X.

1. Rename the existing concept using the X not Y pattern, e.g. X not Y (organism). This states what the concept referred to before the merge.
2. Create a new concept with the plain name X (organism) for the current, broader taxon.
3. Place the renamed concept and the existing Y concept as subtypes of the new concept.
4. Retain the Y concept unchanged. Its meaning, the organisms formerly classified as Y, has not changed.

#### Split into more than two taxa

Where the original taxon has been divided into more than two taxa, naming them all in the FSN is impractical. Use the _sensu lato_ pattern instead:

1. Rename the existing concept X sensu lato (organism).
2. Create a new concept with the plain name X (organism) for the current, narrower taxon.
3. Place X and each of the other successor taxa as subtypes of the renamed concept, and redistribute their subtypes.
4. Move synonyms that apply only to the narrower taxon to the new concept.

The FSN alone does not say what the broader sense covers. Its subtypes do, so every successor taxon must be placed under the renamed concept.

#### Partial transfer

An authority moves part of taxon X, such as a subspecies W, to another taxon Z, and X keeps its name. The existing concept for X now refers to more than the current taxon X.

* If the transferred part has its own concept, use the disjoint pattern. Rename the existing concept X and/or W (organism), create a new concept X (organism), and place the new concept and W as subtypes of the renamed concept. W is also placed under Z.
* If the transferred part has no concept, use the sensu lato pattern described above.

#### Original meaning not known

If it cannot be established whether the concept was used in the broad or the narrow sense of the name, do not revise the FSN, because a revised FSN would assert a meaning that cannot be confirmed.  Inactivate the concept as Ambiguous, with POSSIBLY EQUIVALENT TO each current concept that the original meaning may correspond to.

### When to apply

To limit maintenance, SNOMED International does not track taxonomic revisions proactively. This guidance is applied only on request, only when the change comes from an authoritative source, and only where the affected concept has documented use. Otherwise the concept is left unchanged.

The FSN patterns in this guidance (X and/or Y, X not Y, X sensu lato) are used only to preserve the meaning of existing organism concepts after a taxonomic revision. They are not a pattern for new content. Groupings of organisms that a laboratory cannot distinguish, such as 717196000 |Acinetobacter alcaligenes or Acinetobacter lwoffii (finding)| remain findings and are outside the scope of this guidance.

### Documentation in Authoring Platform

Cite the external source in the authoring task, and add a release note naming the affected concepts.
