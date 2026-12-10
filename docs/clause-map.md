# Clause-to-phase map

Unicode Standard Annex #44, Unicode Character Database, revision 38, dated 2026-09-02, Unicode 18.0.0. The pin is `references/tr44-38.html`. No corrigendum of revision 38 is pinned. The undated latest URL is not this edition.

The clause map is the leaf list below. Classes are in `ontology/properties.ttl`. The spine declares none.

Decide one row of the reference table for each construct before the first axiom of that construct. The same rows are in the module comments.

| Construct | Relation | Where it is written |
|---|---|---|
| gUFO | Import | Spine. `http://purl.org/nemo/gufo#` |
| markup | Import | Spine. Publication, formal language, constraint, violation, amends, and alignsWith stay there |
| UAX #9 | T2 citation | `ontology/references.ttl`. Not imported |
| UAX #15 | T2 citation | `ontology/references.ttl`. Not imported. No normalization form is declared |
| UAX #29 | T2 citation | `ontology/references.ttl`. Not imported |
| UAX #31 | T2 citation | `ontology/references.ttl`. Not imported. XID_Start stays a database property |
| UTS #10 | T2 citation | `ontology/references.ttl`. Not imported |
| UTS #18 | T2 citation | `ontology/references.ttl`. Not imported |
| CLDR | T2 citation | `ontology/references.ttl`, modeled by the UTS #35 ontology. Not imported |
| Unicode Standard 18.0.0 | T4 citation | A-box. Not imported |
| UAX #41 revision 38 | T4 citation | A-box. Same revision as that ontology. Common-reference keys are not database constructs. Not imported |
| UAX #11, #14, #24, #34, #38, #42, #45, #50, #57, #60 | T4 citation | A-box. Not imported |
| UTR #23, UTS #37, #39, #46, #51, #58 | T4 citation | A-box. Not imported |
| Errata, stability policy | T4 citation | A-box. Not imported |

XDM, the function library, serialization, and the grove are not named. `markup:alignsWith` is not declared.

How a class uses gUFO is recorded on the class. Property types are a powertype: each type is an instance of `uax44:PropertyType` and a subclass of `uax44:CharacterProperty`. Binary narrows enumeration. Catalog does not, because catalog values are extended in later versions.

| Phase | Module | Leaves |
|---|---|---|
| P1 | `ontology/foundational.ttl` | No domain class. The annex individual and the T4 citations are in the A-box |
| P2 | `ontology/properties.ttl` | Every leaf below |

The leaf enumeration is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. Predicates are the `cov` vocabulary at `https://hiltonroscoe.com/ns/gufo/coverage#`. Individuals stay in this namespace, and coverage local names use `Coverage-`.

Front matter, acknowledgments, the modification list, the revision keyword, and the change history are not leaves. The references section is a leaf because it names the bibliography.

| Leaf | Title | Status | Encoded term or rationale |
|---|---|---|---|
| `1-introduction` | 1 Introduction | encoded | CharacterProperty |
| `2-conformance` | 2 Conformance | encoded | PropertyStatus |
| `2-1-simple-and-derived-properties` | 2.1 Simple and Derived Properties | encoded | SimpleProperty |
| `2-1-1-simple-properties` | 2.1.1 Simple Properties | encoded | SimpleProperty |
| `2-1-2-derived-properties` | 2.1.2 Derived Properties | encoded | DerivedProperty |
| `2-1-3-properties-dependent-on-external-specifications` | 2.1.3 Properties Dependent on External Specifications | recorded | This revision names no current external specification. The emoji dependency used through version 12.1 was brought into the database at version 13.0. OWL 2 DL does not state that historical version interval. |
| `2-2-use-of-default-values` | 2.2 Use of Default Values | encoded | hasDefaultValue |
| `2-3-stability-of-releases` | 2.3 Stability of Releases | encoded | ReleaseStability |
| `2-3-1-changes-to-properties-between-releases` | 2.3.1 Changes to Properties Between Releases | recorded | Which assignments a later version may change is a condition on code-point tables. OWL 2 DL does not state those tables. |
| `2-3-2-obsolete-properties` | 2.3.2 Obsolete Properties | encoded | ObsoleteProperty |
| `2-3-3-deprecated-properties` | 2.3.3 Deprecated Properties | encoded | DeprecatedProperty |
| `2-3-4-stabilized-properties` | 2.3.4 Stabilized Properties | encoded | StabilizedProperty |
| `2-3-5-provisional-properties` | 2.3.5 Provisional Properties | encoded | provisional |
| `3-documentation` | 3 Documentation | recorded | The section introduces documentation files that are not the property data files. Those files are cited with their annexes. |
| `3-1-character-properties-in-the-standard` | 3.1 Character Properties in the Standard | recorded | The formal property definitions sit in the Unicode Standard, which this ontology cites and does not import. |
| `3-2-the-character-property-model` | 3.2 The Character Property Model | encoded | PropertyModel |
| `3-3-nameslist-html` | 3.3 NamesList.html | recorded | NamesList.html is a documentation listing of character names. The name of each character is the name data, and OWL 2 DL does not restate that listing. |
| `3-4-standardizedvariants-html` | 3.4 StandardizedVariants.html | recorded | StandardizedVariants.html is obsolete documentation of variation sequences. The sequence table is not a property class. |
| `3-5-emoji-variation-sequences` | 3.5 Emoji Variation Sequences | recorded | Emoji variation sequences are documented with UTS #51, which is cited and not imported. OWL 2 DL does not restate the sequence table. |
| `3-6-unihan-and-uax-38` | 3.6 Unihan and UAX #38 | recorded | Unihan properties are documented by UAX #38, which is cited and not imported. Provisional Han properties are not declared in this namespace. |
| `3-7-utc-source-ideographs-and-uax-45` | 3.7 UTC-Source Ideographs and UAX #45 | recorded | UTC-source ideograph data are documented by UAX #45, which is cited and not imported. |
| `3-8-east-asian-scripts-and-uax-60` | 3.8 East Asian Scripts and UAX #60 | recorded | Non-Han ideographic data are documented by UAX #60, which is cited and not imported. |
| `3-9-data-file-comments` | 3.9 Data File Comments | encoded | FieldComment |
| `3-10-obsolete-documentation-files` | 3.10 Obsolete Documentation Files | recorded | The obsolete documentation files are a historical list. They are not properties of this revision. |
| `4-data-files` | 4 Data Files | encoded | DataFile |
| `4-1-directory-structure` | 4.1 Directory Structure | recorded | The versioned public directory is a URL path layout. OWL 2 DL does not state that path tree. |
| `4-1-1-ucd-files-proper` | 4.1.1 UCD Files Proper | recorded | The ucd subdirectory holds the property data files already named as data-file individuals. The subdirectory path is a URL layout. |
| `4-1-2-ucd-xml-files` | 4.1.2 UCD XML Files | recorded | The XML files are the UAX #42 representation, which is cited and not imported. |
| `4-1-3-charts` | 4.1.3 Charts | recorded | Code charts are images of the repertoire. They are not a property assignment. |
| `4-1-4-beta-review-considerations` | 4.1.4 Beta Review Considerations | recorded | A beta directory is an unpublished review tree. It is not the stable release this ontology pins. |
| `4-1-5-file-directory-differences-for-early-releases` | 4.1.5 File Directory Differences for Early Releases | recorded | Early releases used different directory names. OWL 2 DL does not state that historical path list. |
| `4-2-file-format-conventions` | 4.2 File Format Conventions | encoded | DataFileSyntax |
| `4-2-1-data-fields` | 4.2.1 Data Fields | encoded | DataField |
| `4-2-2-code-points-and-sequences` | 4.2.2 Code Points and Sequences | encoded | CodePoint |
| `4-2-3-code-point-ranges` | 4.2.3 Code Point Ranges | encoded | CodePointRange |
| `4-2-4-comments` | 4.2.4 Comments | encoded | FieldComment |
| `4-2-5-code-point-labels` | 4.2.5 Code Point Labels | encoded | CodePointLabelTag |
| `4-2-6-multiple-properties-in-one-data-file` | 4.2.6 Multiple Properties in One Data File | recorded | Which column holds the property name is an order of fields on a line. OWL 2 DL does not state that order. The file that states each property is encoded. |
| `4-2-7-binary-property-values` | 4.2.7 Binary Property Values | encoded | BinaryValue |
| `4-2-8-multiple-values-for-properties` | 4.2.8 Multiple Values for Properties | encoded | MultivaluedProperty |
| `4-2-9-default-values` | 4.2.9 Default Values | encoded | hasDefaultValue |
| `4-2-9-1-complex-default-values` | 4.2.9.1 Complex Default Values | recorded | A complex default is a per-property formula over other properties. OWL 2 DL does not state those formulas. |
| `4-2-10-missing-conventions` | 4.2.10 @missing Conventions | encoded | MissingConvention |
| `4-2-11-empty-fields` | 4.2.11 Empty Fields | encoded | EmptyField |
| `4-2-12-text-encoding` | 4.2.12 Text Encoding | encoded | TextEncoding |
| `4-2-13-line-termination` | 4.2.13 Line Termination | encoded | LineEnding |
| `4-2-14-other-conventions` | 4.2.14 Other Conventions | recorded | The remaining filename exceptions are special cases of particular files. They are not a second syntax. |
| `4-2-15-other-file-formats` | 4.2.15 Other File Formats | recorded | HTML, PDF, and XML files are not the semicolon data syntax. The XML form is UAX #42, which is cited and not imported. |
| `4-3-file-list` | 4.3 File List | recorded | The non-property file list is a table whose rows point at other annexes. OWL 2 DL does not restate each documentation-file row. The property-bearing files are data-file individuals. |
| `4-4-zipped-files` | 4.4 Zipped Files | recorded | A zip archive packages the versioned directory. The packaging is not a property assignment. |
| `4-5-ucd-in-xml` | 4.5 UCD in XML | recorded | The XML spelling of the database is UAX #42, which is cited and not imported. It is not a second property model. |
| `4-5-1-uax-42` | 4.5.1 UAX #42 | recorded | UAX #42 is the cited XML schema. This module does not import an ontology of it and does not declare its elements. |
| `4-5-2-xml-file-list` | 4.5.2 XML File List | recorded | The XML file list is a table of UAX #42 documents. OWL 2 DL does not restate each file name. |
| `5-properties` | 5 Properties | encoded | CharacterProperty |
| `5-1-property-index` | 5.1 Property Index | recorded | The property index is an alphabetical listing of the property table. The properties are encoded from the table. |
| `5-2-about-the-property-table` | 5.2 About the Property Table | encoded | PropertyType |
| `5-3-property-definitions` | 5.3 Property Definitions | encoded | CharacterProperty |
| `5-3-1-derivation-of-indic-conjunct-break` | 5.3.1 Derivation of Indic_Conjunct_Break | recorded | The derivation of Indic_Conjunct_Break is a set formula over script and category values. OWL 2 DL does not state that formula. |
| `5-4-derived-extracted-properties` | 5.4 Derived Extracted Properties | recorded | Extracted files restate properties that the property table already names. The extraction walk is not a new property. |
| `5-5-contributory-properties` | 5.5 Contributory Properties | encoded | contributory |
| `5-6-case-and-case-mapping` | 5.6 Case and Case Mapping | recorded | Case mappings are per-character strings in the case data files. OWL 2 DL does not state those mappings. The mapping properties are in the property table. |
| `5-7-property-value-lists` | 5.7 Property Value Lists | encoded | PropertyValue |
| `5-7-1-general-category-values` | 5.7.1 General Category Values | encoded | GeneralCategoryValue |
| `5-7-2-bidirectional-class-values` | 5.7.2 Bidirectional Class Values | encoded | BidiClassValue |
| `5-7-3-character-decomposition-mapping` | 5.7.3 Character Decomposition Mapping | recorded | A decomposition mapping is a per-character string. OWL 2 DL does not state those mappings. The property is in the property table. |
| `5-7-4-canonical-combining-class-values` | 5.7.4 Canonical Combining Class Values | recorded | Canonical combining classes are a numeric assignment for each code point. OWL 2 DL does not state that assignment table. |
| `5-7-5-decompositions-and-normalization` | 5.7.5 Decompositions and Normalization | recorded | Normalization forms are defined by UAX #15, which is cited and not imported. This module does not declare a normalization form. |
| `5-7-6-properties-whose-values-are-sets-of-values` | 5.7.6 Properties Whose Values Are Sets of Values | encoded | MultivaluedProperty |
| `5-8-property-and-property-value-aliases` | 5.8 Property and Property Value Aliases | encoded | PropertyAlias |
| `5-8-1-property-aliases` | 5.8.1 Property Aliases | recorded | Property alias rows are the alias data file. OWL 2 DL does not restate each alias row. The alias class is encoded. |
| `5-8-2-property-value-aliases` | 5.8.2 Property Value Aliases | recorded | Property value alias rows are the alias data file. OWL 2 DL does not restate each alias row. |
| `5-9-matching-rules` | 5.9 Matching Rules | encoded | LooseMatchRule |
| `5-9-1-matching-numeric-property-values` | 5.9.1 Matching Numeric Property Values | encoded | lm1 |
| `5-9-2-matching-character-names` | 5.9.2 Matching Character Names | encoded | lm2 |
| `5-9-3-matching-symbolic-values` | 5.9.3 Matching Symbolic Values | encoded | lm3 |
| `5-10-invariants` | 5.10 Invariants | recorded | An invariant is a condition on assignments in this version and later versions. The condition ranges over the code-point tables. |
| `5-10-1-character-property-invariants` | 5.10.1 Character Property Invariants | recorded | Each character-property invariant is a condition on property assignments. OWL 2 DL does not state those assignment conditions one by one. |
| `5-10-2-ucd-file-format-invariants` | 5.10.2 UCD File Format Invariants | recorded | Each file-format invariant is a condition on the bytes of a data file. OWL 2 DL does not state those byte conditions. |
| `5-10-3-invariants-in-implementations` | 5.10.3 Invariants in Implementations | recorded | An implementation invariant is a condition on a program that reads the database. OWL 2 DL does not state that program. |
| `5-11-validation` | 5.11 Validation | recorded | Validation is a check that a data file matches the property model. The check walks the file. |
| `5-11-1-enumerated-and-binary-properties` | 5.11.1 Enumerated and Binary Properties | recorded | Validating an enumerated or binary property checks each listed value against the closed value set. OWL 2 DL does not state that file walk. |
| `5-11-2-canonical-combining-class-property` | 5.11.2 Canonical_Combining_Class Property | recorded | Validating Canonical_Combining_Class checks numeric classes in the data file. OWL 2 DL does not state that check. |
| `5-11-3-unihan-properties` | 5.11.3 Unihan Properties | recorded | Unihan validation is specified with UAX #38, which is cited and not imported. |
| `5-11-4-other-properties` | 5.11.4 Other Properties | recorded | Validation of the remaining properties walks their data files. OWL 2 DL does not state those walks. |
| `5-11-5-validation-of-multivalued-properties` | 5.11.5 Validation of Multivalued Properties | recorded | Validating a multivalued property checks a list of values on one code point. OWL 2 DL does not state that list walk. |
| `5-12-deprecation` | 5.12 Deprecation | encoded | DeprecatedProperty |
| `5-13-property-apis` | 5.13 Property APIs | recorded | The section gives informative advice about programming interfaces. It does not add a property or a file. |
| `5-14-character-age` | 5.14 Character Age | encoded | Age |
| `6-test-files` | 6 Test Files | recorded | Test files supply cases for algorithms defined in other annexes. Those annexes are cited and not imported. |
| `6-1-normalizationtest-txt` | 6.1 NormalizationTest.txt | recorded | NormalizationTest.txt supplies cases for UAX #15, which is cited and not imported. OWL 2 DL does not restate the test rows. |
| `6-2-segmentation-test-files-and-documentation` | 6.2 Segmentation Test Files and Documentation | recorded | Segmentation tests supply cases for the segmentation annexes, which are cited and not imported. |
| `6-3-bidirectional-test-files` | 6.3 Bidirectional Test Files | recorded | Bidirectional tests supply cases for UAX #9, which is cited and not imported. |
| `references` | References | encoded | uax41 |

Competency questions live in `cq/foundational-cq.ttl` and `cq/properties-cq.ttl`. A negative is `cq:form` `inconsistency`. An expected count of 0 does not pass.

