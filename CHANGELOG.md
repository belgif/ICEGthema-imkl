# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

### Added
- AP: Missing tags for GeneriekeLink, Adres, Netwerk, LinkSet, Knoop, Link, Meeteenheid, Lengteeenheid, 
  Nutsvoorzieningnetwerkelement.verticalPositionDetail, Nutsvoorzieningnetwerk.beschermdGebied
- VOC: EAP file and config
- VOC: templates

### Changed
- AP: Apply PascalCase and CamelCase
- AP: Replace abbreviations
- AP: Use values of label-en for missing values in ap-label-en
- AP: Use values of definition-en for missing values in ap-definition-en
- AP: Use values of label-nl for missing values in ap-label-nl
- VOC: Apply PascalCase and CamelCase
- VOC: Use values of label-nl for missing values in ap-label-nl
- VOC: Replace abbreviations

### Removed
- AP: Empty `ap-usageNote-nl` values
- AP: Empty `ap-usageNote-en` values
- AP: Empty `usageNote-nl` values
- AP: Empty `usageNote-en` values
- AP: Empty `ap-definition-en` values
- AP: Empty `ap-definition-nl` values
- AP: Empty `definition-en` values
- AP: Empty `definition-nl` values
- AP: Tag `parentUri` of PositionalAccuracy
- VOC: Empty `ap-usageNote-nl` values
- VOC: Empty `ap-usageNote-en` values
- VOC: Empty `usageNote-nl` values
- VOC: Empty `usageNote-en` values
- VOC: Empty `ap-definition-en` values
- VOC: Empty `ap-definition-nl` values
- VOC: Empty `definition-en` values
- VOC: Empty `definition-nl` values
- VOC: Tag `parentUri` of PositionalAccuracy

### Fixed
- AP: Nutsvoorzieninglink.startknoop NL definition
- AP: Nutsvoorzieninglink.eindknoop NL definition

## 3.0

### Aanpassingen [versie 3.0](https://belgif.github.io/thematic/models/cable-pipe/) tov [versie 2.3](https://overheid.vlaanderen.be/help/file/1176/download?token=ndmVBd4y).
- OPMERKING: de oude versie was louter op een XML-platform gericht, de nieuwe default op een RDF-platform maar ook andere platformen (waaronder XML) zijn mogelijk.
- Zelfspecialisaties geëlimineerd
  - IMKL:ElictricityCable, IMKL:TelocommunicationsCable, IMKL:OilGasChemicalPipe, IMKL:SerwerPipe, IMKL:ThermalPipe, IMKL:ActivityComplex, IMKL:Duct, IMKL:Pipe, IMKL:Appurtenance, IMKL:Tower, IMKL:Pole, IMKL:Manhole, IMKL:Cabinet. 
- Betekenisloze abstracten verwijderd.
  - Kabelspecifiek, KabelEnLeiding, ExtraInformatie, UtilityNetwerorkSpecifiek, LeidingElement, ContainerLeidingElement.
  - De attributen van deze klassen werden verplaatst naar de US:subklassen of US:superklassen.
- Te specifieke attributen veralgemeend.
  - KabelEnleiding:isBovengrondsZichtbaar met datatype Boolean is nu NutsvoorzieningLinkset.zichtbaarheid met datatype Zichtbaarheidtype.
  - KabelEnLeiding.risocotype met datatype Boolean is nu NutsvoorzieningLinkset.risico met datatype Risocotype.
  - KabelEnLeiding.kleur met datatype StringOrNilReason is nu NutsvoorzieningLinkset.uiterlijk met datatype Uiterlijk (met attribuut Uiterlijk.kleur).
  - KabelEnLeiding.liggingNauwkeurigheid met datatype Nauwkeurigheidsvalue is verwijderd. Zie oplossing bij "Verwijzing naar OSLO-Datakwaliteit.".
  - Associaties met Diepte vervangen door associaties met VerticalePositie (zie verder).
  - Attributen van diepte veralgemeend (zie verder).
- Overerving van GNM is nu expliciet.
  - NutsvoorzieningLinkset erft het attribuut link van Linkset.
  - NutsvoorzieningLinksequentie erft het attribuut link van LinkSequentie.
  - Nutsvoorzieninglink erft de attributen midellijnGeometrie, beginKnoop en eindKnoop van Link.
  - NutsvoorzieningKnoop erft de attributen geometrie, beginLink en eindLink van Knoop.
  - Nutsvoorzieningnetwerk erft geografischeNaam van Netwerk.
- Verwijzing naar OSLO-Datakwaliteit.
  - Positionele nauwkeurigheid hoort thuis bij de Geometrie en zit nu in Opmeting via Geometrie.opmeting via Opmeting.nauwkeurigheid van het type Datakwaliteit:PositioneleNauwkeurigheid.
- Andere aanpassingen:
  - Diepte is volledig herwerkt:
    - Superklasse Verticalepositie en nieuwe subklasse Hoogte.
    - Duidelijk onderscheid tussen absolute diepte (Verticalepositie.verticalepositie met datatype DirectePositie, al dan niet TAW) en relatieve diepte (tov een referentieoppervlak, attribuut Verticalepositie.afstand)
    - Klasse Referentieoppervlak zodat daarvan het type (maaiveld of anders), verticalePositie en ligging kan worden opgegeven.
  - Maat is uitgewerkt volgens ISO.
  - ExtraPlan is nu een subklasse Plan van Document.
  - TopografischElement is niet langer gekoppeld aan een andere klasse, er wordt uitgegaan van impliciete koppeling via de geometrie.
  - Analoog voor BeschermdGebied.
  - Annotatie is volledig herwerkt:
    - Link is enkel nog van Annotatie naar netwerkelement.
    - Subklasse Maataanduiding.
    - Relaties geheel/deel toegevoegd.
  - RelatedParty en Contact geschrapt, wordt nu gedekt door Agent.   
