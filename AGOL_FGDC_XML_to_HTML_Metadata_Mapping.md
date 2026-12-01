# Mapping: FGDC CSDGM Metadata XML → AGOL Hub "Full Metadata" HTML

This maps the raw XML you download from an AGOL item (e.g.
`.../info/metadata/metadata.xml`) to the human-readable labels shown when you
request `?output=html` from the same endpoint.

**How this was built:** Esri's ArcGIS metadata editor stores content using its
own internal XML tags (short camelCase names like `dataIdInfo`, `idCitation`,
`resTitle`). When you export/view that content as FGDC CSDGM XML or as the
HTML narrative, it's run through a translator that maps those tags to the
standard FGDC CSDGM element names, then a stylesheet prints the CSDGM label as
plain-English text. The `output=html` transform is essentially the classic
USGS/FGDC "mp"-style FAQ rendering.

I verified the rows marked **[confirmed]** directly against your
`Private_Truck_Stops` XML/HTML pair — the label and value lined up exactly.
The rest are **[expected]** — derived from the fixed FGDC CSDGM schema, which
doesn't change, but I haven't seen them fire in your live output since your
layer's metadata doesn't populate them. If precision matters for a specific
field, fill it in on a test item and confirm the HTML label.

---

## 1. Identification Information

| Esri XML path (your raw file) | FGDC CSDGM element | HTML label rendered |
|---|---|---|
| `dataIdInfo/idCitation/resTitle` | `title` | **Title** [confirmed] |
| `dataIdInfo/idCitation/date/pubDate` | `pubdate` | **Publication Date** [confirmed] |
| `dataIdInfo/idCitation/date/reldate` | `reldate` | Release Date [expected] |
| `dataIdInfo/idCitation/citGeoNm` | `geoform` | Geospatial Data Presentation Form [expected] |
| `dataIdInfo/idCitation/otherCitDet` | `othercit` | **Other Citation Details** [confirmed] |
| `dataIdInfo/idCitation/citOnlineRes/linkage` | `onlink` | Online Linkage (within citation) [expected] |
| `dataIdInfo/idCitation/citRespParty/rpIndName` | `origin` (individual) | **Originator** — printed under Contact Person in your case [confirmed] |
| `dataIdInfo/idCitation/citRespParty/rpOrgName` | `origin` (organization) | **Originator** — printed under Contact Organization [confirmed] |
| `dataIdInfo/idCitation/citRespParty/role/RoleCd` | role code (e.g. originator, publisher) | Not printed as text — controls *which* section the party appears under [confirmed] |
| `dataIdInfo/idCitation/citRespParty/rpCntInfo/cntAddress/*` | `cntaddr` (address parts) | **Contact Address / Address Type / City / State / Postal Code** [confirmed] |
| `dataIdInfo/idCitation/citRespParty/rpCntInfo/cntPhone/voiceNum` | `cntvoice` | **Contact Voice Telephone** [confirmed] |
| `dataIdInfo/idCitation/citRespParty/rpCntInfo/cntOnlineRes/linkage` | `cntemail`/`cntonlin` | Contact... Online Resource [expected] |
| `dataIdInfo/idAbs` | `abstract` | **Abstract** — this is the field that appeared in your HTML but was *absent* from your XML entirely [confirmed absent → confirmed printed elsewhere] |
| `dataIdInfo/idPurp` | `purpose` | Purpose [expected] |
| `dataIdInfo/suppInfo` | `supplinf` | **Supplemental Information** [confirmed] |
| `dataIdInfo/idCredit` | `datacred` | **Data Set Credit** [confirmed] |
| `dataIdInfo/searchKeys/keyword` | `themekey` (uncontrolled) | Theme Keyword [expected] |
| `dataIdInfo/themeKeys/thesaName` + `themeKey` | `themekt` / `themekey` | **Theme / Theme Keyword Thesaurus** [confirmed — shown as "None" when empty] |
| `dataIdInfo/placeKeys/keyword` | `placekey` | Place Keyword [expected] |
| `dataIdInfo/placeKeys/thesaName` | `placekt` | Place Keyword Thesaurus [expected] |
| `dataIdInfo/resConst/Consts/useLimit` | `useconst` | Use Constraints [expected] |
| `dataIdInfo/resConst/LegConsts/othConsts` | `accconst` | **Access Constraints** [confirmed — shown as "None" when empty] |
| `dataIdInfo/resConst/SecConsts/*` | `secinfo` | Security Information [expected] |
| `dataIdInfo/dataChar/CharSetCd` | native character set | Native Data Set Character Set [expected] |
| `dataIdInfo/dataExt/geoEle/GeoBndBox/westBL, eastBL, northBL, southBL` | `westbc, eastbc, northbc, southbc` | Bounding Coordinates (West/East/North/South) [expected — was all `0.00` in yours, likely why it didn't render] |
| `dataIdInfo/tpCat/TopicCatCd` | topic category | Topic Category [expected] |
| `dataIdInfo/resMaint/usrDefFreq/duration` | `update` (custom) | Maintenance and Update Frequency [expected — present in your XML as "Every few years" but I didn't see it fire in the HTML you pasted; worth double-checking] |
| `dataIdInfo/resMaint/maintFreqCd` | `update` (controlled) | Maintenance and Update Frequency [expected] |
| `dataIdInfo/dataLang/languageCode` | `langdata` | Data Set Language [expected] |

## 2. Data Quality Information

| Esri XML path | FGDC CSDGM element | HTML label |
|---|---|---|
| `dataQual/attrAcc/attrAccRpt` | `attraccr` | Attribute Accuracy Report [expected] |
| `dataQual/posAcc/horizPosAcc/*` | `horizpar` | Horizontal Positional Accuracy [expected] |
| `dataQual/posAcc/vertPosAcc/*` | `vertaccr` | Vertical Positional Accuracy [expected] |
| `dataQual/complete` | `complete` | Completeness Report [expected] |
| `dataQual/dataLineage/dataSource/srcCitatn` | `srccite` | Source Information / Source Citation [expected] |
| `dataQual/dataLineage/prcStep/stepDesc` | `procdesc` | **Process Description** (under Lineage) [expected] |
| `dataQual/dataLineage/prcStep/stepDateTime` | `procdate` | Process Date [expected] |

## 3. Spatial Data Organization Information

| Esri XML path | FGDC CSDGM element | HTML label |
|---|---|---|
| `spdoinfo/indSpRef` | `indspref` | Indirect Spatial Reference [expected] |
| `spdoinfo/direct` | `direct` | Direct Spatial Reference Method [expected] |
| `spdoinfo/ptvctinf/esriTerm/efeatyp` | `sdtstype` | SDTS Point and Vector Object Type [expected] |
| `spdoinfo/ptvctinf/esriTerm/efeacnt` | `ptvctcnt` | Point and Vector Object Count [expected] |

## 4. Spatial Reference Information

| Esri XML path | FGDC CSDGM element | HTML label |
|---|---|---|
| `spref/horizSysDef/geograph/*` or `planar/*` | `horizsys` | Horizontal Coordinate System Definition [expected] |
| `spref/horizSysDef/geodetic/horizDatum` | `horizdn` | Geodetic Model / Horizontal Datum Name [expected] |
| `spref/vertCoordSysDef/*` | `vertdef` | Vertical Coordinate System Definition [expected] |

## 5. Entity and Attribute Information

| Esri XML path (your raw file) | FGDC CSDGM element | HTML label rendered |
|---|---|---|
| `eainfo/detailed/enttyp/enttypl` | `enttypl` | **Entity Type Label** [confirmed] |
| `eainfo/detailed/enttyp/enttypd` | `enttypd` | **Entity Type Definition** [confirmed] |
| `eainfo/detailed/enttyp/enttypds` | `enttypds` | Entity Type Definition Source [expected] |
| `eainfo/detailed/attr/attrlabl` | `attrlabl` | Attribute Label [expected] |
| `eainfo/detailed/attr/attrdef` | `attrdef` | Attribute Definition [expected] |
| `eainfo/detailed/attr/attrdomv/*` | `attrdomv` | Attribute Domain Values [expected] |
| `eainfo/overview/eaover` | `eaover` | Entity and Attribute Overview [expected] |
| `eainfo/overview/eadetcit` | `eadetcit` | Entity and Attribute Detail Citation [expected] |

## 6. Distribution Information

| Esri XML path (your raw file) | FGDC CSDGM element | HTML label rendered |
|---|---|---|
| `distInfo/distTranOps/onLineSrc/linkage` | `onlink` (distribution) | Online Linkage (Distribution) [confirmed present in your XML as `withheld`, but did not appear as its own labeled line in the HTML you pasted — likely suppressed because the value was the literal placeholder "withheld"] |
| `distInfo/distributor/rpOrgName` | `distrib` | Distributor [expected] |
| `distInfo/distFormat/formatName` | `formname` | Format Name [expected] |
| `distInfo/distLiab` | `distliab` | Distribution Liability [expected] |
| `distInfo/stdorder/fees` | `fees` | Fees [expected] |

## 7. Metadata Reference Information

| Esri XML path (your raw file) | FGDC CSDGM element | HTML label rendered |
|---|---|---|
| `mdHrLv/ScopeCd` | `Metadata_Hierarchy_Level` | Not printed as its own line in your sample [confirmed absent in your HTML] |
| `mdChar/CharSetCd` | metadata character set | Not printed as its own line in your sample [confirmed absent] |
| `mdContact/role/RoleCd` | role | Controls placement under **Metadata Contact** [confirmed] |
| `mdContact/rpIndName` | `cntperp` (individual) | **Contact Person** [confirmed] |
| `mdContact/rpOrgName` | `cntorgp` (organization) | **Contact Organization** (under Contact Organization Primary) [confirmed] |
| `mdContact/rpCntInfo/cntAddress/city` | `city` | **City** [confirmed] |
| `mdContact/rpCntInfo/cntAddress/postCode` | `postal` | **Postal Code** [confirmed] |
| `mdContact/rpCntInfo/cntAddress/delPoint` | `address` | Address (street) [expected — present in idCitation contact but not mdContact in your sample] |
| `mdContact/rpCntInfo/cntPhone/voiceNum` | `cntvoice` | **Contact Voice Telephone** [confirmed] |
| `mdContact/rpCntInfo/cntAddress/eMailAdd` | `cntemail` | **Contact Electronic Mail Address** [confirmed] |
| *(auto-generated, not user-entered)* | `metstdn` | **Metadata Standard Name** — always "FGDC Content Standard for Digital Geospatial Metadata" for this style [confirmed] |
| *(auto-generated)* | `metstdv` | **Metadata Standard Version** — always "FGDC-STD-001-1998" [confirmed] |
| *(auto-generated)* | `mettc` | **Metadata Time Convention** — always "local time" [confirmed] |
| *(auto-generated)* | `metd` | Metadata Date — did not appear in your HTML [expected but absent in your sample] |

---

## Fields that live *outside* the FGDC XML entirely (AGOL item properties)

These are stored on the AGOL **item itself** (Overview page), not inside the
metadata document. Depending on how your organization's Hub site template is
built, some of these get pulled into the "full metadata" HTML display as a
fallback even when the corresponding FGDC element is empty — which is exactly
what happened with your Abstract.

| AGOL item property | Typical fallback into HTML as |
|---|---|
| `snippet` (Summary, ~250 char limit) | sometimes shown as a short description above the metadata block |
| `description` | **Abstract** — this is almost certainly the source of the abstract text you saw, since it wasn't in your XML |
| `accessInformation` | Data Set Credit (if FGDC `idCredit` is empty) |
| `licenseInfo` | Use Constraints (if FGDC `useconst` is empty) |
| `tags` | Theme Keywords (if FGDC theme keywords are empty) |
| `extent` (item bounding box, auto-computed from the layer) | Bounding Coordinates (more reliable than the FGDC `GeoBndBox`, which is often left at `0.00` as in your file) |

---

## Practical takeaway for auditing your layers

Because AGOL will silently backfill several HTML fields from item properties
when the FGDC element is blank, **the HTML "full metadata" page is not a
reliable proxy for "what's actually in this layer's FGDC XML."** If your goal
is auditing/cleaning the actual XML content (e.g., before publishing to an
external FGDC-compliant catalog like data.gov), work from the raw XML
directly and don't assume that a populated-looking HTML field means the XML
element itself is populated.
