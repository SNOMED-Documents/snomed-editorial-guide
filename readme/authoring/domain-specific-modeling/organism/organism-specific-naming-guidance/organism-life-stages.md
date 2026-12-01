---
layout:
  metadata:
    visible: false
---
# Organism life stages

Concepts in the organism hierarchy represent _fully realized_ organisms. An organism's _life cycle stage_ is a characteristic of a given taxon. It represents different stages of life e.g. egg, larva, and adult.

Organism stages themselves are characteristics common to members of a given taxon.

SNOMED CT allows for the representation of an organism in a specific life cycle stage.

* For example,
  * 337915000 |Homo sapiens (organism)| are organisms. Homo sapiens include humans, in general, as well as children.
  * Childhood is a _life cycle stage_, however it is not an organism.

Similarly,

* An egg of a particular nematode, e.g., 42625000 |Strongyloides stercoralis (organism)| is an organism. It is alive and can pass through other stages appropriate to its species. However, the _egg stage_ of Strongyloides stercoralis is not an organism. Many diagnostic test results, identify organisms ‘participating’ in particular life cycle stages.

For example, the results of a 83033005 |Fecal analysis (procedure)| may identify the presence of 609326000 |Larva of Strongyloides stercoralis (organism)| and 699572004 |Egg of Strongyloides stercoralis (organism) |.

{% hint style="info" %}
**Organism concepts**

Concepts in the organism hierarchy should not represent organism _structures_ (e.g., fungal hyphae). In addition, the word "_stage"_ should be excluded from concepts representing life cycle of an organism (e.g. larval **stage** of a nematode parasite). This does not preclude representations of organisms ‘participating’ in a specific stage of life e.g., 609061000 |Larva of genus Ascaris (organism)|.
{% endhint %}

#### Naming patterns <a href="#naming-patterns" id="naming-patterns"></a>

FSN pattern: (Life cycle stage) of (Taxon including rank, if required) (organism)

* For example,
  * 609043009 | Adult of phylum Nemata (organism)|
  * 699572004 | Egg of Strongyloides stercoralis (organism)|

The name of the rank is included with the first letter lower case, except at the species and subspecies levels, where the Linnaean binomial and trinomial are specified.

PT pattern: (Taxon including rank, if required) (life cycle stage)

* For example,
  * Phylum Nemata adult
  * Strongyloides stercoralis egg

##### Cestode larvae <a href="#cestode-larvae" id="cestode-larvae"></a>

A number of _cestode larvae_ have historically been referred to using Linnaean binomial names that are completely different from corresponding adult (or egg) names.

* For example,
  * 47399003 | Larva of Taenia saginata (organism) |, a human tapeworm, is usually called Cysticercus bovis.

PT pattern: Linnaean binomial of larva OR (Taxon including rank if required) (life cycle stage)

*   For example,

    * Cysticercus bovis
    * Cysticercus cellulosae
    * Class Cestoda larva

    Although rare, a subtype of cestode larva may appear to be a Linnaean trinomial name. This, then, is the PT:

    * Diphyllobothrium latum sparganum

##### Other acceptable synonyms <a href="#other-acceptable-synonyms" id="other-acceptable-synonyms"></a>

Some organisms and stages are referred to in an _adjectival_ form (e.g., Ascarid egg) or by common name (e.g., adult nematode). When used (especially when described as part of a request), these terms may be included as additional synonyms.
