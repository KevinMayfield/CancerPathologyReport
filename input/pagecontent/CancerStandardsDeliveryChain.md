<div class="alert alert-danger" role="alert">
<b>Proof of concept.</b> This implementation guide is a demonstration only. It is
<b>not</b> an authoritative source, is not endorsed by NHS England, the National
Disease Registration Service or HL7, and must not be used for implementation or
clinical purposes. The authoritative sources are the standards each page references -
for example the <a href="https://nhsd-proxy.openprescribing.net/ndrs/data/data-sets/cosd/cosd-pathology-user-guide-v5.0/core---pathology">COSD Pathology User Guide</a>
or <a href="https://standards.nhs.uk/published-standards/palliative-care-coordination-core-content">SCCI1580</a>.
</div>

> Adapted from the NW GMSA use case [Cancer Standards Delivery Chain](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/CancerStandardsDeliveryChain.md), which is itself for information and analysis only, not a planned piece of work. Links to other NW GMSA use case pages point to the source repository; links to the Laboratory Testing and Inter-Laboratory Workflows point to this guide's pages. How this guide fits the chain: it is an example of the **interoperability model** link (HL7 v2 for workflow, FHIR Documents for sharing), and the MDT (tumour board) step is described in [Multidisciplinary Team (MDT) Meeting](MDT.html).

How a cancer pathway could be standardised end to end by joining up the UK
groups that already exist: **PRSB**, **openEHR UK**, **HL7 UK** and **IHE UK**.
Each organisation owns one link in a delivery chain, and each link ends in a
named artefact that becomes the input to the next. **Process** (workflow) and
**information** (content) are modelled in parallel lanes and reconciled in a
single interoperability model, following the pattern in
[How To Engineer Interoperability](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/HowToEngineerInteroperability.md). It
also shows where the European **Laboratory**, **Hospital Discharge** and
**Imaging Reports** fit.

<div>
<svg xmlns="http://www.w3.org/2000/svg" role="img" aria-label="A standards delivery chain for UK cancer care" style="width:100%;height:auto" viewBox="0 0 1920 1200" font-family="Helvetica, Arial, sans-serif">
  <defs>
    <marker id="arr" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="#475569"/>
    </marker>
    <marker id="arrRed" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="#b91c1c"/>
    </marker>
    <marker id="arrInd" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse">
      <path d="M0,0 L10,5 L0,10 z" fill="#6366f1"/>
    </marker>
    <clipPath id="rj"><rect x="950" y="255" width="300" height="315" rx="12"/></clipPath>
  </defs>
  <rect width="1920" height="1200" fill="#f8fafc"/>
  <!-- Title -->
  <text x="80" y="82" font-size="44" font-weight="700" fill="#0f172a">A standards delivery chain for UK cancer care</text>
  <text x="80" y="124" font-size="22" fill="#475569">Process and information modelled in parallel, reconciled in one interoperability model</text>
  <!-- EU band -->
  <rect x="950" y="150" width="888" height="56" rx="10" fill="#eef2ff" stroke="#6366f1" stroke-width="2" stroke-dasharray="8 6"/>
  <text x="1394" y="176" font-size="18" font-weight="700" fill="#3730a3" text-anchor="middle">European references (EHDS): Xt-EHR · HL7 Europe · IHE Europe</text>
  <text x="1394" y="198" font-size="15" fill="#4338ca" text-anchor="middle">Align, don't copy: adopt · adopt with UK extension · deliberately differ (and record why)</text>
  <line x1="1100" y1="208" x2="1100" y2="250" stroke="#6366f1" stroke-width="2.5" marker-end="url(#arrInd)"/>
  <!-- Lane labels -->
  <text x="330" y="244" font-size="15" font-weight="700" fill="#7c3aed" letter-spacing="1.5">PROCESS LANE</text>
  <text x="480" y="244" font-size="14" font-style="italic" fill="#64748b">often already live: HL7 v2 messages + PDF reports</text>
  <text x="330" y="421" font-size="15" font-weight="700" fill="#0f766e" letter-spacing="1.5">INFORMATION LANE</text>
  <text x="510" y="421" font-size="14" font-style="italic" fill="#64748b">adds structured, coded data</text>
  <!-- Need (spanning) -->
  <rect x="80" y="255" width="204" height="315" rx="12" fill="#fff" stroke="#475569" stroke-width="2"/>
  <path d="M80,267 a12,12 0 0 1 12,-12 h180 a12,12 0 0 1 12,12 v52 h-204 z" fill="#475569"/>
  <text x="182" y="281" font-size="15" font-weight="700" fill="#fff" text-anchor="middle">NHSE · Cancer Alliances</text>
  <text x="182" y="304" font-size="15" font-weight="700" fill="#fff" text-anchor="middle">NDRS</text>
  <text x="182" y="385" font-size="20" font-weight="700" fill="#0f172a" text-anchor="middle">Need &amp; scope</text>
  <text x="182" y="420" font-size="15" fill="#475569" text-anchor="middle">Clinical pathway,</text>
  <text x="182" y="442" font-size="15" fill="#475569" text-anchor="middle">use cases,</text>
  <text x="182" y="464" font-size="15" fill="#475569" text-anchor="middle">outcome measures</text>
  <!-- Process lane -->
  <rect x="330" y="255" width="260" height="140" rx="12" fill="#fff" stroke="#64748b" stroke-width="2"/>
  <path d="M330,267 a12,12 0 0 1 12,-12 h236 a12,12 0 0 1 12,12 v40 h-260 z" fill="#64748b"/>
  <text x="460" y="289" font-size="16" font-weight="700" fill="#fff" text-anchor="middle">Clinicians · Business analysts</text>
  <text x="460" y="337" font-size="19" font-weight="700" fill="#0f172a" text-anchor="middle">Workflow requirements</text>
  <text x="460" y="362" font-size="14" fill="#475569" text-anchor="middle">Current &amp; future process,</text>
  <text x="460" y="381" font-size="14" fill="#475569" text-anchor="middle">actors, user stories</text>
  <rect x="640" y="255" width="260" height="140" rx="12" fill="#fff" stroke="#7c3aed" stroke-width="2"/>
  <path d="M640,267 a12,12 0 0 1 12,-12 h236 a12,12 0 0 1 12,12 v40 h-260 z" fill="#7c3aed"/>
  <text x="770" y="289" font-size="20" font-weight="700" fill="#fff" text-anchor="middle">IHE UK · Volume 1</text>
  <text x="770" y="337" font-size="19" font-weight="700" fill="#0f172a" text-anchor="middle">Process model</text>
  <text x="770" y="362" font-size="14" fill="#475569" text-anchor="middle">BPMN, DMN, actors &amp; transactions,</text>
  <text x="770" y="381" font-size="14" fill="#475569" text-anchor="middle">sequence &amp; state diagrams</text>
  <!-- Information lane -->
  <rect x="330" y="430" width="260" height="140" rx="12" fill="#fff" stroke="#0f766e" stroke-width="2"/>
  <path d="M330,442 a12,12 0 0 1 12,-12 h236 a12,12 0 0 1 12,12 v40 h-260 z" fill="#0f766e"/>
  <text x="460" y="464" font-size="20" font-weight="700" fill="#fff" text-anchor="middle">PRSB</text>
  <text x="460" y="512" font-size="19" font-weight="700" fill="#0f172a" text-anchor="middle">Information requirements</text>
  <text x="460" y="537" font-size="14" fill="#475569" text-anchor="middle">Clinically endorsed</text>
  <text x="460" y="556" font-size="14" fill="#475569" text-anchor="middle">headings &amp; definitions</text>
  <rect x="640" y="430" width="260" height="140" rx="12" fill="#fff" stroke="#1d4ed8" stroke-width="2"/>
  <path d="M640,442 a12,12 0 0 1 12,-12 h236 a12,12 0 0 1 12,12 v40 h-260 z" fill="#1d4ed8"/>
  <text x="770" y="464" font-size="20" font-weight="700" fill="#fff" text-anchor="middle">openEHR UK</text>
  <text x="770" y="512" font-size="19" font-weight="700" fill="#0f172a" text-anchor="middle">Data model</text>
  <text x="770" y="537" font-size="14" fill="#475569" text-anchor="middle">Archetypes, templates,</text>
  <text x="770" y="556" font-size="14" fill="#475569" text-anchor="middle">SNOMED CT bindings</text>
  <!-- Lanes inform each other -->
  <line x1="770" y1="399" x2="770" y2="426" stroke="#475569" stroke-width="2" stroke-dasharray="4 3" marker-start="url(#arr)" marker-end="url(#arr)"/>
  <text x="782" y="418" font-size="13" font-style="italic" fill="#475569">inform each other</text>
  <!-- Interoperability model (rejoin) -->
  <rect x="950" y="255" width="300" height="315" rx="12" fill="#fff"/>
  <g clip-path="url(#rj)">
    <rect x="950" y="255" width="150" height="64" fill="#c2410c"/>
    <rect x="1100" y="255" width="150" height="64" fill="#7c3aed"/>
  </g>
  <rect x="950" y="255" width="300" height="315" rx="12" fill="none" stroke="#334155" stroke-width="2"/>
  <text x="1025" y="295" font-size="20" font-weight="700" fill="#fff" text-anchor="middle">HL7 UK</text>
  <text x="1175" y="284" font-size="20" font-weight="700" fill="#fff" text-anchor="middle">IHE UK</text>
  <text x="1175" y="306" font-size="14" fill="#fff" text-anchor="middle">Volumes 2 &amp; 3</text>
  <text x="1100" y="360" font-size="20" font-weight="700" fill="#0f172a" text-anchor="middle">Interoperability model</text>
  <text x="1100" y="388" font-size="14" fill="#475569" text-anchor="middle">FHIR IG on UK Core · HL7 v2</text>
  <text x="1100" y="407" font-size="14" fill="#475569" text-anchor="middle">Transactions: MHD, QEDm,</text>
  <text x="1100" y="426" font-size="14" fill="#475569" text-anchor="middle">XTB-WD, PDQm, IUA</text>
  <text x="1100" y="445" font-size="14" fill="#475569" text-anchor="middle">openEHR ↔ FHIR mapping</text>
  <rect x="970" y="456" width="260" height="30" rx="8" fill="#dcfce7"/>
  <text x="1100" y="476" font-size="13" font-weight="700" fill="#166534" text-anchor="middle">adds data sharing: EU Health Data API</text>
  <rect x="970" y="494" width="260" height="58" rx="8" fill="#fef3c7"/>
  <text x="1100" y="518" font-size="14" font-weight="700" fill="#92400e" text-anchor="middle">Where the two lanes are</text>
  <text x="1100" y="538" font-size="14" font-weight="700" fill="#92400e" text-anchor="middle">reconciled: expect conflicts here</text>
  <!-- Test -->
  <rect x="1300" y="255" width="250" height="315" rx="12" fill="#fff" stroke="#0369a1" stroke-width="2"/>
  <path d="M1300,267 a12,12 0 0 1 12,-12 h226 a12,12 0 0 1 12,12 v52 h-250 z" fill="#0369a1"/>
  <text x="1425" y="281" font-size="16" font-weight="700" fill="#fff" text-anchor="middle">Connectathons ·</text>
  <text x="1425" y="304" font-size="16" font-weight="700" fill="#fff" text-anchor="middle">conformance testing</text>
  <text x="1425" y="385" font-size="20" font-weight="700" fill="#0f172a" text-anchor="middle">Test &amp; assure</text>
  <text x="1425" y="420" font-size="15" fill="#475569" text-anchor="middle">Workflow and content</text>
  <text x="1425" y="442" font-size="15" fill="#475569" text-anchor="middle">tested together,</text>
  <text x="1425" y="464" font-size="15" fill="#475569" text-anchor="middle">multi-vendor evidence</text>
  <!-- Adopt -->
  <rect x="1590" y="255" width="248" height="315" rx="12" fill="#fff" stroke="#15803d" stroke-width="2"/>
  <path d="M1590,267 a12,12 0 0 1 12,-12 h224 a12,12 0 0 1 12,12 v52 h-248 z" fill="#15803d"/>
  <text x="1714" y="281" font-size="16" font-weight="700" fill="#fff" text-anchor="middle">NHSE / DAPB · Alliances</text>
  <text x="1714" y="304" font-size="16" font-weight="700" fill="#fff" text-anchor="middle">techUK</text>
  <text x="1714" y="385" font-size="20" font-weight="700" fill="#0f172a" text-anchor="middle">Approve &amp; adopt</text>
  <text x="1714" y="420" font-size="15" fill="#475569" text-anchor="middle">Mandate, funding,</text>
  <text x="1714" y="442" font-size="15" fill="#475569" text-anchor="middle">procurement clauses</text>
  <!-- Arrows -->
  <g stroke="#475569" stroke-width="2.5" marker-end="url(#arr)" fill="none">
    <line x1="288" y1="325" x2="326" y2="325"/>
    <line x1="288" y1="500" x2="326" y2="500"/>
    <line x1="594" y1="325" x2="636" y2="325"/>
    <line x1="594" y1="500" x2="636" y2="500"/>
    <path d="M904,325 H925 V380 H946"/>
    <path d="M904,500 H925 V445 H946"/>
    <line x1="1254" y1="412" x2="1296" y2="412"/>
    <line x1="1554" y1="412" x2="1586" y2="412"/>
  </g>
  <!-- Feedback loop -->
  <path d="M1425,572 V598 H460 V576" fill="none" stroke="#b91c1c" stroke-width="2.5" stroke-dasharray="7 5" marker-end="url(#arrRed)"/>
  <path d="M770,598 V576" fill="none" stroke="#b91c1c" stroke-width="2.5" stroke-dasharray="7 5" marker-end="url(#arrRed)"/>
  <rect x="885" y="586" width="430" height="24" fill="#f8fafc"/>
  <text x="1100" y="604" font-size="17" font-style="italic" fill="#b91c1c" text-anchor="middle">Test findings go back to the link that owns the defect</text>
  <!-- NHS Trusts and diagnostic services band -->
  <rect x="80" y="622" width="1758" height="124" rx="14" fill="#e8f1fb" stroke="#005eb8" stroke-width="2"/>
  <text x="100" y="648" font-size="15" font-weight="700" fill="#005eb8" letter-spacing="1.5">NHS TRUSTS &amp; DIAGNOSTIC SERVICES (pathology &amp; imaging networks, CDCs, GLHs)</text>
  <g font-size="14" fill="#0b3b6e" text-anchor="middle">
    <text x="182" y="680">Cancer managers, MDT</text>
    <text x="182" y="699">coordinators raise the</text>
    <text x="182" y="718">problem &amp; set priorities</text>
    <text x="460" y="680">Clinical &amp; BA staff map today's</text>
    <text x="460" y="699">process &amp; workarounds; clinicians</text>
    <text x="460" y="718">join PRSB consultations</text>
    <text x="770" y="680">CCIOs &amp; informaticians</text>
    <text x="770" y="699">review BPMN models</text>
    <text x="770" y="718">and archetypes</text>
    <text x="1100" y="680">Integration teams, regional</text>
    <text x="1100" y="699">integration engines; EPR, LIMS,</text>
    <text x="1100" y="718">RIS/PACS suppliers</text>
    <text x="1425" y="680">Pilot sites;</text>
    <text x="1425" y="699">Connectathon</text>
    <text x="1425" y="718">participants</text>
    <text x="1714" y="680">Deploy &amp; configure,</text>
    <text x="1714" y="699">DCB0160 clinical safety,</text>
    <text x="1714" y="718">benefits evidence</text>
  </g>
  <g stroke="#005eb8" stroke-width="1.5" stroke-dasharray="3 3">
    <line x1="307" y1="662" x2="307" y2="730"/>
    <line x1="615" y1="662" x2="615" y2="730"/>
    <line x1="925" y1="662" x2="925" y2="730"/>
    <line x1="1275" y1="662" x2="1275" y2="730"/>
    <line x1="1570" y1="662" x2="1570" y2="730"/>
  </g>
  <!-- Shared report layer -->
  <rect x="80" y="772" width="1758" height="156" rx="14" fill="#fffbeb" stroke="#d97706" stroke-width="2"/>
  <text x="100" y="816" font-size="22" font-weight="700" fill="#92400e">Shared report layer</text>
  <text x="100" y="846" font-size="15" fill="#92400e">Built once through</text>
  <text x="100" y="866" font-size="15" fill="#92400e">the chain, reused by</text>
  <text x="100" y="886" font-size="15" fill="#92400e">every pathway</text>
  <g text-anchor="middle">
    <rect x="337" y="788" width="470" height="124" rx="10" fill="#fff" stroke="#d97706" stroke-width="1.5"/>
    <text x="572" y="820" font-size="22" font-weight="700" fill="#0f172a">Laboratory Report</text>
    <text x="572" y="846" font-size="16" fill="#475569">Histopathology · tumour markers · genomics</text>
    <text x="572" y="870" font-size="15" fill="#92400e">HL7 Europe Lab · IHE LAB / PaLM</text>
    <text x="572" y="897" font-size="15" font-weight="700" fill="#005eb8">Produced by pathology networks &amp; GLHs (LIMS)</text>
    <rect x="852" y="788" width="470" height="124" rx="10" fill="#fff" stroke="#d97706" stroke-width="1.5"/>
    <text x="1087" y="820" font-size="22" font-weight="700" fill="#0f172a">Hospital Discharge Report</text>
    <text x="1087" y="846" font-size="16" fill="#475569">Surgery · acute oncology · end of life</text>
    <text x="1087" y="870" font-size="15" fill="#92400e">Builds on PRSB eDischarge · HL7 Europe HDR</text>
    <text x="1087" y="897" font-size="15" font-weight="700" fill="#005eb8">Produced by trusts (EPR)</text>
    <rect x="1367" y="788" width="470" height="124" rx="10" fill="#fff" stroke="#d97706" stroke-width="1.5"/>
    <text x="1602" y="820" font-size="22" font-weight="700" fill="#0f172a">Imaging Report</text>
    <text x="1602" y="846" font-size="16" fill="#475569">Staging · response assessment · surveillance</text>
    <text x="1602" y="870" font-size="15" fill="#92400e">HL7 Europe Imaging · IHE XDS-I / MADO</text>
    <text x="1602" y="897" font-size="15" font-weight="700" fill="#005eb8">Produced by imaging networks &amp; CDCs (RIS/PACS)</text>
  </g>
  <!-- Specialised by -->
  <line x1="1087" y1="931" x2="1087" y2="975" stroke="#475569" stroke-width="2.5" marker-end="url(#arr)"/>
  <text x="1105" y="959" font-size="17" fill="#334155">Specialised for cancer: synoptic pathology · TNM staging · response assessment</text>
  <!-- Cancer pathway -->
  <text x="100" y="1020" font-size="22" font-weight="700" fill="#0f172a">Cancer</text>
  <text x="100" y="1048" font-size="22" font-weight="700" fill="#0f172a">pathway</text>
  <g text-anchor="middle">
    <path d="M337,985 h270 l25,45 l-25,45 h-270 z" fill="#e2e8f0"/>
    <text x="477" y="1025" font-size="19" font-weight="700" fill="#0f172a">Referral / FDS</text>
    <text x="477" y="1050" font-size="14" fill="#005eb8">GP → trust</text>
    <path d="M638,985 h270 l25,45 l-25,45 h-270 l25,-45 z" fill="#e2e8f0"/>
    <text x="790" y="1025" font-size="19" font-weight="700" fill="#0f172a">Diagnostics</text>
    <text x="790" y="1050" font-size="14" fill="#005eb8">CDCs · pathology · imaging · GLH</text>
    <path d="M939,985 h270 l25,45 l-25,45 h-270 l25,-45 z" fill="#0f172a"/>
    <text x="1091" y="1025" font-size="19" font-weight="700" fill="#fff">MDT outcome</text>
    <text x="1091" y="1050" font-size="14" fill="#fbbf24">Trust MDTs · pilot step</text>
    <path d="M1240,985 h270 l25,45 l-25,45 h-270 l25,-45 z" fill="#e2e8f0"/>
    <text x="1392" y="1025" font-size="19" font-weight="700" fill="#0f172a">Treatment</text>
    <text x="1392" y="1050" font-size="14" fill="#005eb8">Trusts · cancer centres</text>
    <path d="M1541,985 h272 l25,45 l-25,45 h-272 l25,-45 z" fill="#e2e8f0"/>
    <text x="1695" y="1025" font-size="19" font-weight="700" fill="#0f172a">Follow-up</text>
    <text x="1695" y="1050" font-size="14" fill="#005eb8">Trusts · primary care</text>
  </g>
  <!-- Footer -->
  <line x1="80" y1="1115" x2="1838" y2="1115" stroke="#cbd5e1" stroke-width="1.5"/>
  <text x="80" y="1160" font-size="22" fill="#0f172a"><tspan font-weight="700">Start small:</tspan> take the MDT outcome through both lanes with pilot trusts and diagnostic services, finishing at a multi-vendor Connectathon.</text>
</svg>
</div>

### References

1. [PRSB Standards](https://theprsb.org/standards/) - clinical headings for records and documents
2. [openEHR Clinical Knowledge Manager](https://ckm.openehr.org/ckm/) - archetypes and templates
3. [HL7 UK Core](https://simplifier.net/hl7fhirukcorer4) - FHIR base profiles for England
4. [IHE Technical Frameworks](https://profiles.ihe.net/) - including XTB-WD (tumour board workflow), MHD, XDS, XDS-I, PDQm, IUA and ATNA
5. [European Health Data Space (EHDS)](https://health.ec.europa.eu/ehealth-digital-health-and-care/european-health-data-space-regulation-ehds_en) - priority categories of the European EHR Exchange Format
6. [Xt-EHR](https://www.xt-ehr.eu/) - EU Joint Action, logical models for the EHDS priority categories
7. HL7 Europe [Laboratory Report](https://build.fhir.org/ig/hl7-eu/laboratory/), [Hospital Discharge Report](https://build.fhir.org/ig/hl7-eu/hdr/) and [Imaging Report](https://build.fhir.org/ig/hl7-eu/imaging/) implementation guides
8. [How To Engineer Interoperability](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/HowToEngineerInteroperability.md) - the Use Case format and Base → Core → Specialty pattern this page applies
9. [Clinical Document Display Guidance](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/ClinicalDocumentDisplayGuidance.md) - presentation of the reports described here
10. [Cancer Background Information for Use Cases](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/CancerNOS.md)
11. [BPMN 2.0](https://www.omg.org/spec/BPMN/2.0.2/) and [DMN](https://www.omg.org/dmn/) (OMG) - process and decision modelling notations
12. [IHE XDW](https://profiles.ihe.net/ITI/TF/Volume1/ch-30.html) and [XTB-WD](MDT.html) - IHE cross-enterprise workflow and workflow definitions
13. [BPMN for HODS](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/NorthWestChildrensCancer/BPMN%20for%20HODS.xml) - an existing regional BPMN example (Haematology Oncology Diagnostics)
14. [HL7 Europe Health Data API 1.0.0-ballot](https://hl7.eu/fhir/health-data-api/1.0.0-ballot/en/) - document and resource access for EHDS data
15. [FHIR Resource Access and FHIR Document Access](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/FHIRResourceAndDocumentAccess.md), [Narrative Reports and Discrete Results](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/NarrativeAndDiscreteResults.md) and [HL7 v2 Standardisation](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/HL7v2StandardisationArticle-Short.md) - related regional pages

### The principle: one link, one owner, one artefact

Interoperability rarely fails because the standards don't exist. It fails
because the people who define *what* information matters, *how* it is
structured, *how* it moves and *how* systems coordinate work on separate
timelines with separate backlogs, and their outputs drift apart. Typical
examples are clinical headings that drift away from the FHIR profiles meant
to carry them, and openEHR templates and FHIR logical models that end up
competing.

### The chain

| Link | Lead | Question answered | Artefact handed on | Cancer example |
|---|---|---|---|---|
| **Need and scope** | NHS England cancer programme, Cancer Alliances, NDRS | Which problem are we solving, and for whom? | Clinical pathway, use cases, outcome measures | "The MDT outcome isn't reliably available to the GP and the treating trust within 24 hours" |
| *Process lane:* **Workflow requirements** | Clinicians and business analysts (Cancer Alliances, trusts) | How does the work actually happen today, and how should it happen? | Current and future process, actors, user stories | Who prepares the MDT list, who records the decision, who must be told and by when |
| *Process lane:* **Process model** | **IHE UK** (Volume 1, analysis and design) | Which actors, tasks, decisions and hand-offs make up the workflow? | BPMN, DMN, actor/transaction and sequence diagrams, task state models | MDT preparation → discussion → outcome → notification, as BPMN; referral triage rules as DMN |
| *Information lane:* **Information requirements** | **PRSB** | What do clinicians and patients need, in their own words? | Clinically endorsed headings, definitions and cardinality | MDT outcome, cancer referral, care plan / end-of-treatment summary, aligned with COSD and RCPath datasets |
| *Information lane:* **Data model** | **openEHR UK** | How exactly is each concept structured and coded? | Archetypes and templates in CKM, SNOMED CT bindings | TNM staging, histopathology synoptic, MDT decision, SACT regimen, performance status |
| **Interoperability model** (lanes rejoin) | **HL7 UK** (with NHS England for UK Core) and **IHE UK** (Volumes 2 and 3) | How do the workflow and the content travel between systems? | FHIR IG on UK Core, HL7 v2 where needed, IHE transactions and content mapping, UK national extensions, openEHR ↔ FHIR mapping | Condition, Observation (stage, biomarkers), CarePlan, DiagnosticReport, Task; XTB-WD, MHD / XDS, PIXm / PDQm, IUA / ATNA; mCODE as an international reference |
| **Test and assure** | IHE UK Connectathons, HL7 UK FHIR events, NHS England conformance | Does it work across vendors? | Test scripts, reference implementations, integration statements | Multi-vendor MDT scenario: PAS → MDT system → EPR → GP → shared care record |
| **Approve and adopt** | NHS England / DAPB, Cancer Alliances, techUK | Is it mandated, funded and procured? | Information standard notice, procurement clauses, rollout plan | MDT outcome exchange written into Cancer Alliance and ICS procurement |
{:.grid}

```mermaid
flowchart LR
    N[Need and scope<br/>NHSE, Cancer Alliances, NDRS]
    subgraph PL [Process lane]
        W[Workflow requirements<br/>Clinicians, BAs] --> PM[Process model<br/>IHE UK Volume 1<br/>BPMN, DMN, actors]
    end
    subgraph IL [Information lane]
        P[Information requirements<br/>PRSB] --> O[Data model<br/>openEHR UK]
    end
    N --> W
    N --> P
    PM -. inform each other .- O
    PM --> IM[Interoperability model<br/>HL7 UK + IHE UK Vol 2/3]
    O --> IM
    IM --> T[Test and assure<br/>Connectathons, conformance]
    T --> A[Approve and adopt<br/>NHSE / DAPB, techUK]
    T -. defects return to the owning link .-> PM
    T -. defects return to the owning link .-> P
    EU[EU references<br/>Xt-EHR, HL7 Europe, IHE Europe] -. align, don't copy .-> IM
```

### Process modelling, in parallel with the information path

Data models alone don't tell an implementer *when* information is created,
*who* is responsible for it, or *what happens next*. A technically correct
FHIR exchange can still fail clinically if the workflow it supports was
never agreed. So the process lane runs **alongside** the information lane,
not after it, both starting from the same clinical pathway.

This is IHE **Volume 1** (analysis and design) work, carried out with
clinicians and business analysts. IHE UK owns it, but it is not limited to
re-using published IHE profiles: for a new pathway it produces the business
analysis products first, then looks for existing profiles that fit.

**Business analysis products**

| Product | Purpose | Cancer example |
|---|---|---|
| Current and future process narrative | What happens today, including workarounds, and what will change | MDT lists compiled by hand from several PAS and LIMS sources |
| **BPMN** collaboration / process diagrams | Tasks, hand-offs and responsibilities across organisations (swimlanes per organisation or role) | Referral → triage → diagnostics → MDT → treatment decision → GP notification |
| **DMN** decision tables | Business rules kept separate from the process | Faster Diagnosis Standard triage, reflex testing rules, who must be notified of an MDT outcome |
| Actor / transaction diagrams | Which systems take which roles, mapped to IHE actors | MDT system as XTB-WD Workflow Manager; EPR as Document Source; shared care record as Document Repository |
| Sequence diagrams | Order and timing of interactions | MDT outcome published, notification sent, GP retrieves document |
| Task / state models | Lifecycle of the work item | MDT case: requested → scheduled → discussed → outcome agreed → patient informed |
| Use case narratives and user stories | Testable statements for each actor | "As a GP, I receive the MDT outcome within 24 hours of the meeting" |
{:.grid}

The process model then selects or defines IHE **Volume 2** transactions, and
the information lane supplies **Volume 3** content. Where an existing IHE or
regional Volume 1 pattern fits, such as XDW / XTB-WD for tumour boards or
the regional [Laboratory Testing Workflow](LTW.html)
and [Inter Laboratory Workflow](ILW.html), it is
reused rather than redrawn. BPMN models can also become executable, for
example through FHIR `Task` and `PlanDefinition`, or IHE XDW workflow
documents.

**The lanes inform each other.** The process model shows which information is
needed at each step, which often adds or removes PRSB headings. The data model
shows which states and identifiers the workflow must carry. They are
reconciled formally in the **interoperability model**, the step most likely
to surface genuine disagreements, so the joint board should expect and plan
for them rather than assume they will resolve themselves.

### Practicalities: what each stage adds

The chain rarely starts from a blank sheet. Each stage adds a different kind
of value on top of what is already running, and each is worth having on its
own.

| Stage | What it usually looks like in practice | What it adds | Limits |
|---|---|---|---|
| **Process lane** (workflow) | Often **already delivered**: HL7 v2 orders and results (`OML`/`ORM`, `ORU_R01`) and **PDF reports** sent as `MDM_T02`, point to point through trust and regional integration engines | Writes down the workflow that already works, then standardises the actors, triggers, routing and identifiers, and closes the order-to-report loop | Content is mostly narrative or PDF, every sender does it slightly differently, and messages only go to recipients known in advance |
| **Information lane** (content) | **Structured, coded data**: SNOMED CT, LOINC, TNM staging, synoptic pathology | Data can be used for MDT preparation, decision support, COSD and research rather than only read. It can often be carried in the existing HL7 v2 messages as coded `OBX` segments, so it adds value without changing the transport (see [Narrative Reports and Discrete Results](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/NarrativeAndDiscreteResults.md)) | Still messaging: the sender decides who receives the data, and each recipient keeps its own copy |
| **FHIR + IHE** (interoperability model) | **Data sharing** through the [HL7 Europe Health Data API](https://hl7.eu/fhir/health-data-api/1.0.0-ballot/en/): document access (IHE MHD ITI-67 / ITI-68, publication via ITI-105), resource access (IPA, IHE QEDm), patient lookup (PDQm) and authorisation (IUA, SMART Backend Services) | Any authorised consumer, such as the MDT, the treating trust, the GP, a shared care record or the patient, can **find and retrieve** data when they need it. Reports are available as documents (Patient Summary, Laboratory Report, Hospital Discharge Report, Imaging Report, found by LOINC document type) or as individual resources (`DiagnosticReport`, `Observation`, `Condition`). See [FHIR Resource Access and FHIR Document Access](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/FHIRResourceAndDocumentAccess.md) | Needs a FHIR repository or API and authorisation infrastructure in place |
{:.grid}

**Why HL7 v2 can't solve data sharing.** HL7 v2 is messaging: when an event
happens, the sender decides who receives the data. It has no standard way
for a consumer to search for a patient's records, find documents or
retrieve them later, and no standard authorisation model. Sharing across
organisations and regions, and cross-border exchange under EHDS, needs that
find-and-retrieve model, which is what the Health Data API provides.

**The practical route is to build on HL7 v2, not replace it.**

1. Keep HL7 v2 messaging for the workflow that already works.
2. Enrich those messages with coded data from the information lane.
3. Build a FHIR repository from the same messages and expose it through the Health Data API.

This gives data sharing without changing every sending system. See
[HL7 v2 Standardisation](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/HL7v2StandardisationArticle-Short.md) for how
this has been done for North West genomics.

**Cancer example**

- *Today:* the MDT outcome is a PDF sent to the GP as an `MDM_T02` message.
- *With the information lane:* diagnosis, stage and treatment intent travel as coded data in the same message.
- *With FHIR + IHE:* the MDT outcome and the laboratory and imaging reports behind it are available through the Health Data API. The treating trust, the GP and the shared care record can each retrieve the current version when they need it, rather than relying on whatever copy was sent to them.

**The Single Patient Record is heading the same way.** The internals of
NHS England's Single Patient Record (SPR) are starting to look similar to the
EU Health Data API, with the same split between documents and data:

| EU Health Data API | SPR building block | What it provides |
|---|---|---|
| **Document access** (Document Access Provider, IHE MHD ITI-67 / ITI-68) | **National Record Locator (NRL)**, with documents held in a national store or by the provider | A Document API: find and retrieve a patient's reports and letters, such as PDFs and FHIR Documents |
| **Resource access** (Resource Access Provider, IPA / IHE QEDm) | **Patient Data Manager (PDM)** | A Data API: structured, coded results and other clinical data held nationally, for example from the Pathology FHIR API and UGR Phase 2 |
{:.grid}

So the FHIR + IHE stage of this chain is not only about EHDS alignment. A
service built to the Health Data API patterns, offering both document access
and resource access, should fit the national SPR as well. For the cancer
pathway, the MDT outcome and the laboratory and imaging reports would be found
through the NRL as documents, while the coded diagnosis, stage and results
would come from PDM as data. See
[Informatics Issues - 2.5 National services are designed service by service](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/InformaticsIssues.md#25-national-services-are-designed-service-by-service),
the EU Health Data API
[EHR System Composition Patterns](https://build.fhir.org/ig/euridice-org/eu-health-data-api/en/ehr-system-composition.html)
and [Document Sharing Options](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/DocumentSharingXDSXCAMHD.md) for more detail.

The Health Data API is a ballot version (1.0.0-ballot, STU1) and may change
before publication. The SPR design is also still developing.

### Where NHS Trusts and diagnostic services fit

The standards bodies own the links of the chain, but they don't deliver
care or run the systems. **NHS Trusts** and **diagnostic services**
(pathology networks, imaging networks, Community Diagnostic Centres and
Genomic Laboratory Hubs) take part at every link. They are the source of the
requirements, the experts who check the models, the producers and consumers
of the reports, and in the end the organisations that deploy the standard.

| Link | NHS Trusts | Diagnostic services |
|---|---|---|
| **Need and scope** | Cancer managers, MDT coordinators and clinical leads raise the problem and help set priorities with the Cancer Alliance | Pathology and imaging network leads raise turnaround, requesting and reporting problems |
| **Workflow requirements** (process lane) | Clinical and business analyst staff describe today's process, including manual steps and workarounds, and test the future process | Laboratory and radiology staff describe requesting, specimen and image handling, reporting and result routing |
| **Process model** (process lane) | CCIOs and clinical informaticians review the BPMN and DMN models | Laboratory and imaging informaticians check that the actors and transactions match their LIMS, RIS and PACS |
| **Information requirements** (information lane) | Clinicians take part in PRSB consultations | Pathologists and radiologists bring the RCPath and RCR dataset requirements |
| **Data model** (information lane) | Clinical informaticians review archetypes and templates in CKM | Domain experts review laboratory and imaging archetypes |
| **Interoperability model** | Integration teams and regional integration engines check the specs can be built; EPR suppliers comment on profiles | LIMS, RIS and PACS suppliers comment on profiles and transactions |
| **Test and assure** | Pilot sites; trusts and their suppliers take part in Connectathons | Pilot networks; LIMS, RIS and PACS suppliers take part in Connectathons |
| **Approve and adopt** | Deploy and configure, carry out DCB0160 clinical safety assessment, collect benefits evidence, add the standard to procurement | Deploy in LIMS, RIS and PACS, carry out DCB0160, report on turnaround and completeness |
{:.grid}

**Producers and consumers of the shared reports**

| Report | Produced by | Consumed by |
|---|---|---|
| Laboratory Report | Pathology networks and GLHs (LIMS) | Requesting clinician, MDT, GP, shared care record |
| Hospital Discharge Report | Trusts (EPR) | GP, community services, treating trust, shared care record |
| Imaging Report | Imaging networks and CDCs (RIS / PACS) | Requesting clinician, MDT, treating trust, shared care record |
{:.grid}

**The regional layer.** Trusts and diagnostic services rarely meet the
national standards directly. Integrated Care Systems, Cancer Alliances,
pathology and imaging networks, regional integration engines and shared care
records sit between them. They turn the national standards into regional
implementation guidance and integration (as this IG does for North West
genomics). They also feed what they learn from deployment back up the chain.

Manufacturers carry out DCB0129 clinical safety assessment for their
products. The deploying trusts and diagnostic services carry out DCB0160, so
both need to be involved before go-live, not only at the end.

### Worked example: the MDT outcome

The two lanes run at the same time:

**Process lane**

1. **Clinicians and business analysts** map how MDTs run today across the trusts in scope: how cases are listed, who prepares imaging and pathology, how the decision is recorded and who is told.
2. **IHE UK** turns this into a BPMN model of MDT preparation → discussion → outcome → notification, DMN tables for who must be notified, a task state model for the MDT case, and an actor/transaction diagram that maps the systems onto XTB-WD and MHD actors.

**Information lane**

1. **PRSB** brings together oncologists, clinical nurse specialists, pathologists, GPs and patients to agree the MDT outcome headings: diagnosis, stage, performance status, treatment intent, recommended plan, key worker, and whether the patient has been informed.
2. **openEHR UK** models each heading, reusing international archetypes such as TNM staging and Problem/Diagnosis, specialising only where the UK needs to, and publishes an *MDT Outcome* template.

**Lanes rejoin**

1. **HL7 UK and IHE UK** produce the interoperability model: FHIR profiles built on UK Core for the content and the MDT case `Task`, IHE transactions for the workflow (XTB-WD, MHD, PDQm, IUA/ATNA), and the published template-to-FHIR mapping. Conflicts between the lanes, for example a "patient informed" heading with no step in the process that captures it, are resolved here.
2. **Connectathon**: MDT system vendors, EPR suppliers, GP systems and shared care record platforms test the workflow and the content together, end to end. Each defect goes back to the link that owns it.

The same pattern repeats for the rest of the pathway: referral and the
Faster Diagnosis Standard, diagnostics, treatment (SACT, radiotherapy,
surgery) and personalised stratified follow-up.

### Shared report layer: Laboratory, Discharge and Imaging Reports

The EHDS sets out priority categories for the European EHR Exchange Format:
the **Patient Summary** and **ePrescription/eDispensation**, followed by the
**Laboratory Report**, **Hospital Discharge Report** and **Imaging Report**.
The UK is not bound by EHDS, but vendors sell into both markets, cross-border
care (Northern Ireland and Ireland) and research need it, and aligning now
costs far less than retrofitting later. See also
[Data Security - EHDS](https://github.com/nw-gmsa/nw-gmsa-use-cases/blob/main/DataSecurity.md#european-health-data-space-ehds).

These reports are **not cancer-specific work**. A cancer pathway uses them
heavily, but so does every other pathway, so they are built once through the
same chain and reused everywhere.

| | **Laboratory Report** | **Hospital Discharge Report** | **Imaging Report** |
|---|---|---|---|
| **Use in cancer care** | Histopathology and cytology, tumour markers, genomics, SACT pre-treatment bloods | Surgical admissions, acute oncology, end-of-life care | Staging CT, MRI and PET-CT, response assessment, surveillance |
| **PRSB** | Diagnostic report headings aligned to the European sections | Start from the existing eDischarge / Transfer of Care standard; gap analysis against the European headings | Report headings (indication, technique, findings, impression, recommendation) plus cancer staging elements |
| **openEHR UK** | International laboratory archetypes; RCPath cancer synoptic templates as specialisations | Discharge template from existing archetypes (problems, procedures, medications, follow-up) | Imaging archetypes; TNM, response criteria and lesion measurements for cancer |
| **HL7 UK** | UK Core-derived profiles checked against HL7 Europe Laboratory; aligned with NHS pathology FHIR and terminology (SNOMED CT, LOINC, PaLM) | Composition conformant with both UK Core and HL7 Europe HDR | DiagnosticReport / ImagingStudy aligned to HL7 Europe Imaging; decide the FHIR ↔ DICOM SR relationship |
| **IHE UK** | IHE Laboratory / PaLM workflow; sharing via MHD or XDS | MHD / XDS, PDQm / PIXm, IUA / ATNA | XDS-I / MADO so the report links to the images; IHE Radiology workflow |
| **Testing focus** | Results reaching requester, GP and MDT | Trust to GP and community, shared care record | Report and images reaching the MDT and treating trust |
{:.grid}

For each report, a gap analysis against Xt-EHR and HL7 Europe leads to one
of three recorded decisions: **adopt as-is**, **adopt with a UK extension**,
or **deliberately differ** (with the reason).

Suggested order: Laboratory first (highest volume, feeds everything else),
Imaging next (critical for staging, most complex image linkage), Discharge
last (the UK starting point is strongest).

The cancer pathway then only adds what is genuinely cancer-specific:
synoptic pathology, TNM staging and response assessment. The MDT outcome
*references* the same laboratory and imaging report instances rather than
modelling them again.

### Making it work

1. **A joint pathway board** - one named lead per organisation, a clinical lead and a Cancer Alliance sponsor, owning **one prioritised backlog, not four**.
2. **Agree early where each model lives** - PRSB owns *meaning*, openEHR owns *detailed structure and terminology binding*, IHE Volume 1 owns *process*, FHIR owns *exchange shape*, IHE Volumes 2 and 3 own *interaction*.
3. **Traceability** - every FHIR element traces back to a clinical heading and an openEHR path, and every IHE transaction traces back to a BPMN task or hand-off, held in a shared repository so the impact of a change is visible downstream.
4. **One shared calendar** - process modelling workshops, PRSB consultation, CKM review, HL7 UK ballot and IHE UK Connectathon timed so each output lands just before the next link needs it, with both lanes reaching the interoperability model together.
5. **Named European liaisons** - HL7 UK with HL7 Europe, IHE UK with IHE Europe, openEHR UK with the international archetype community, PRSB giving clinical sign-off on any divergence.
6. **Secondary uses** - NDRS maps COSD, Cancer Waiting Times and the SACT dataset to the same models, so direct-care data feeds national datasets without re-keying.

### Pitfalls

- **Starting at FHIR** - without the clinical content and models, the profiles encode one vendor's view.
- **Modelling data without the workflow** - the exchange is technically correct but doesn't match how the work is done, so the information arrives at the wrong time or to the wrong person.
- **Bringing IHE in late** - process, identity, consent and transport decisions often force changes to the content model.
- **No conformance test or procurement hook** - the standard won't be adopted.
- **Over-specialising** - cancer work should strengthen the shared core, not fork it.

### Start small

Take **one step, the MDT outcome**, through both lanes with a small number
of pilot trusts and diagnostic services: a BPMN process model alongside PRSB
headings and an openEHR template, reconciled into FHIR profiles and IHE
transactions, and tested at a multi-vendor Connectathon. A three-to-six-month pilot shows whether the governance model
works before it is scaled to the whole pathway.
