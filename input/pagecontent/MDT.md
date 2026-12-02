<div class="alert alert-danger" role="alert">
<b>Proof of concept.</b> This implementation guide is a demonstration only. It is
<b>not</b> an authoritative source, is not endorsed by NHS England, the National
Disease Registration Service or HL7, and must not be used for implementation or
clinical purposes. The authoritative sources are the standards each page references -
for example the <a href="https://nhsd-proxy.openprescribing.net/ndrs/data/data-sets/cosd/cosd-pathology-user-guide-v5.0/core---pathology">COSD Pathology User Guide</a>
or <a href="https://standards.nhs.uk/published-standards/palliative-care-coordination-core-content">SCCI1580</a>.
</div>

The cancer **multidisciplinary team (MDT) meeting** - called a **Tumour Board
Review** (TBR) in IHE and in much of Europe - is where specialists, often from
several organisations, review a patient's reports and images and agree a
recommendation for treatment. The MDT depends on documents produced earlier in the
pathway: it can only be as good as the laboratory, genomic, imaging and discharge
reports that reach it.

IHE describes the MDT workflow in the **Cross-enterprise Tumor Board Workflow
Definition (XTB-WD)** profile. This page shows where it sits in the cancer pathway
and which reports each MDT needs. The detail of the XTB-WD workflow (task states,
actor groupings, XDW metadata) is not covered here at present.

### References

- [Cross-enterprise Tumor Board Workflow Definition](https://wiki.ihe.net/index.php/Cross-enterprise_Tumor_Board_Workflow_Definition) - IHE wiki profile page
- [IHE PCC Technical Framework Supplement - XTB-WD](https://www.ihe.net/uploadedFiles/Documents/PCC/IHE_PCC_Suppl_XTB-WD.pdf) - Rev. 1.2, Trial Implementation, 4 November 2014
- [IHE ITI Cross-Enterprise Document Workflow (XDW)](https://profiles.ihe.net/ITI/TF/Volume1/ch-30.html) - the shared workflow document XTB-WD is built on
- HL7 Europe [Laboratory Report](https://build.fhir.org/ig/hl7-eu/laboratory/), [Hospital Discharge Report](https://build.fhir.org/ig/hl7-eu/hdr/) and [Imaging Report](https://build.fhir.org/ig/hl7-eu/imaging/) implementation guides
- [Cancer Standards Delivery Chain](CancerStandardsDeliveryChain.html) - the MDT outcome as the first step to standardise
- [Cancer Pathway](CancerPathway.html) - the stages of the pathway around the MDT

### The MDT in the Cancer Pathway

Redrawn from XTB-WD Figure X.1-1, *XTB-WD in relation to the oncological pathway*.
The same five-step workflow is used twice: at the **pre-operative MDT**, after
diagnosis, and at the **post-operative MDT**, after therapy.

```mermaid
flowchart TB
    subgraph PATH["Oncological pathway"]
        direction TB
        SCR["Screening"] --> DIA["Diagnosis"]
        DIA --> PRE["MDT (pre-op)"]
        PRE --> THE["Therapy"]
        THE --> POST["MDT (post-op)"]
        POST --> FU["Follow-up"]
        FU --> PAL["Palliative care"]
    end
    THE --> SUR["Surgery"]
    THE --> CHE["Chemotherapy"]
    THE --> RAD["Radiotherapy"]
    subgraph XTB["XTB-WD"]
        direction TB
        T1["Request TBR"] --> T2["Schedule TBR"] --> T3["Prepare TBR"] --> T4["TBR Meeting"] --> T5["Finalize TBR"]
    end
    PRE -.-> XTB
    POST -.-> XTB
    classDef mdt fill:#e8dcb0,stroke:#8a7a3c
    class PRE,POST mdt
```

In outline, the five XTB-WD steps are:

| Step | What happens | Main document produced |
|---|---|---|
| Request TBR | The referring clinician asks for the patient to be discussed and attaches the reports that led to the diagnosis | MDT referral |
| Schedule TBR | The MDT chair or coordinator checks the referral and lists the patient for a meeting | Listing decision |
| Prepare TBR | Members review the reports and images before the meeting; radiology and pathology may give a second opinion | Comments, second-opinion reports |
| TBR Meeting | The team discusses the case and agrees a diagnosis, stage and recommendation | Preliminary MDT outcome |
| Finalize TBR | The chair validates the outcome, which is sent to the referrer, the GP and others | **MDT outcome** |
{:.grid}

### Reports the MDT Needs

XTB-WD does not define the content of the documents; it leaves that to the
deployment. In practice the MDT relies on four kinds of report - the same report
types that the EHDS prioritises for European exchange (see
[Cancer Standards Delivery Chain](CancerStandardsDeliveryChain.html#shared-report-layer-laboratory-discharge-and-imaging-reports)).

```mermaid
flowchart LR
    subgraph DOCS["Reports"]
        direction TB
        LAB["Laboratory Report<br/>incl. Cancer Pathology Report"]
        GEN["Genomic Report"]
        IMG["Imaging Report"]
        DIS["Hospital Discharge Report"]
    end
    PRE["MDT (pre-op)<br/>diagnosis, clinical stage,<br/>treatment plan"]
    POST["MDT (post-op)<br/>pathological stage,<br/>adjuvant treatment,<br/>follow-up"]
    LAB -- "biopsy" --> PRE
    GEN -- "biomarkers,<br/>Lynch triage" --> PRE
    IMG -- "staging" --> PRE
    LAB -- "resection" --> POST
    GEN -- "resection,<br/>germline" --> POST
    IMG -- "response" --> POST
    DIS -- "surgical admission" --> POST
    PRE --> OUT1[/"MDT outcome"/]
    POST --> OUT2[/"MDT outcome"/]
    classDef mdt fill:#e8dcb0,stroke:#8a7a3c
    class PRE,POST mdt
```

| Report | MDT (pre-op) | MDT (post-op) | In this guide |
|---|---|---|---|
| **Laboratory Report** | Biopsy [Cancer Pathology Report](StructureDefinition-CancerPathologyComposition.html) (histology, grade, MMR immunohistochemistry); tumour markers and pre-treatment bloods ([Pathology Test Result](StructureDefinition-PathologyTestResultComposition.html)) | Resection Cancer Pathology Report - pathological TNM, margins, lymph nodes, tumour regression; post-operative bloods | Volume 3; orders and results by [LTW](LTW.html) |
| **Genomic Report** | Somatic biomarkers that guide first treatment; reflex Lynch syndrome triage (MLH1 promoter hypermethylation) | Tests on the resection specimen; germline results and family referral | [Genomic Testing and Reporting](Genomics.html); reflex order by [ILW](ILW.html) |
| **Imaging Report** | Staging CT, MRI or PET-CT - clinical TNM, metastases | Response assessment after neoadjuvant treatment; post-operative baseline | [Imaging and Radiology](Imaging.html) |
| **Hospital Discharge Report** | Usually not available - unless an emergency admission led to the diagnosis | Surgical admission - procedure, complications, recovery; acute oncology admissions | Out of scope ([HL7 Europe HDR](https://build.fhir.org/ig/hl7-eu/hdr/)) |
{:.grid}

The MDT outcome should **reference** these report instances rather than copy them,
so that the treating trust, the GP and later MDTs see the same versions. A poor
prognosis at either MDT can raise a Task to complete the
[Palliative Care Record](StructureDefinition-PalliativeCareRecordComposition.html)
(see [Palliative and End of Life Care](EndOfLifeCare.html)).

**Open:**

- The content of the MDT referral and MDT outcome - no agreed PRSB or national MDT
  outcome standard has been identified; the registry view is the
  [COSD Cancer Care Plan](https://digital.nhs.uk/ndrs/data/data-sets/cosd/cosd-user-guide-v10/core---cancer-care-plan).
- Whether English MDTs would adopt XTB-WD (an XDW workflow document) or a FHIR
  `Task`-based equivalent, and over which document sharing (XDS or MHD).
- XTB-WD is written for surgery as the main therapy ("pre-op" / "post-op"); MDTs in
  England also review patients before and after non-surgical treatment and at
  recurrence.
