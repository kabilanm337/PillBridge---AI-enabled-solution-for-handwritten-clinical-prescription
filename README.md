# PillBridge

**A clinician-verified, text-free medication platform for patients who cannot confidently read conventional prescriptions.**

PillBridge is a proposed HealthTech solution for **Unscripted 2026 – Track 02: Care for Patients Who Can't Read**. It aims to help patients understand and follow prescribed medication instructions through standardised visual symbols, regional-language audio and reminders—without requiring them to read the patient-facing medication plan.

> **Project status:** This README describes the Round 1 proposal. It does not claim that the complete system, clinical workflow, or a trained AI model has already been built or clinically validated. The hackathon demonstration is planned around synthetic prescription cases. A simulated reviewer is not clinical approval.

## 1. The Problem

Conventional prescriptions communicate important dosing instructions through written words and numbers. Some patients cannot read these instructions confidently or may not understand the language or script used. After a patient leaves a clinic, it can also be difficult to know whether the instructions were understood and followed.

PillBridge is designed for:

- People with low literacy who manage daily or multiple-medication schedules.
- Older adults and people who find text-heavy digital tools difficult to use.
- Migrant patients who may not read the language or script used on a prescription.

Misunderstood instructions can contribute to missed or repeated doses and interruptions in treatment. PillBridge's design priority is to make the patient-facing plan usable through visuals and audio rather than written instructions.

## 2. Proposed Solution

PillBridge is a **clinician-verified, text-free medication platform**. A patient or caregiver uploads a photograph of a printed prescription. The system extracts candidate medication details, flags uncertain fields and sends the extraction for professional review. Only approved information is delivered to the patient.

The patient-facing experience is designed around:

- **Standardised visual icons:** A text-free visual schedule for communicating medication instructions.
- **Regional-language audio:** Spoken instructions in a supported regional language.
- **Smart reminders:** Reminders to help patients follow the approved schedule.
- **A zero-text patient interface:** Patient-facing menus and instructions are designed not to require reading.

The proposed icon and regional-voice approach is intended to use predefined symbols and text-to-speech rather than generative AI inventing patient instructions.

## 3. How It Works

1. **Upload** — The patient or caregiver photographs and uploads the printed prescription.
2. **Extract** — Image preprocessing and OCR/NLP digitise candidate medicine, dose, timing and food-rule fields. Automated checks flag low-confidence or uncertain fields.
3. **Review** — A qualified reviewer compares the extracted information side-by-side with the original prescription and approves, corrects or rejects it.
4. **Understand** — After approval, the patient receives a text-free visual schedule, regional-language audio instructions and reminders.
5. **Evaluate** — The prototype is tested with synthetic cases and a labelled evaluation set.

**Release rule:** Unverified information must never reach the patient. If a field is unclear, missing or uncertain, it is flagged for review rather than guessed.

## 4. System Architecture

The architecture separates automated extraction from the mandatory human-review gate.

```mermaid
flowchart TD
    A[Patient or caregiver web app] --> B[Prescription image upload]
    B --> C[Python and FastAPI backend]
    C --> D[Image preprocessing with OpenCV]
    D --> E[OCR and NLP extraction]
    E --> F[Field extraction and validation checks]
    F --> G[Uncertainty flags]
    G --> H[Reviewer dashboard]
    H --> I{Reviewer decision}
    I -->|Correct or approve| J[Approved medication data]
    I -->|Reject / needs clarification| K[Hold from patient delivery]
    J --> L[Text-free visual schedule]
    J --> M[Regional-language audio]
    J --> N[Smart reminders]
```

### Main Components

- **Patient and caregiver web app:** Prescription upload and access to the approved text-free patient plan.
- **Reviewer dashboard:** Side-by-side comparison of the source prescription and extracted fields, with approve/correct/reject actions.
- **Backend:** API and workflow control, authentication and role-based access.
- **OCR/NLP and checks:** Extraction of prescription fields, confidence/uncertainty handling and validation rules.
- **Review and delivery:** Only approved data is used to generate the patient-facing visual plan, audio and reminders.

## 5. AI, Data and Adaption Plan

The proposal uses OCR and NLP for prescription digitisation and field extraction. The technologies listed for the initial architecture are:

- **PaddleOCR** for printed text.
- **TrOCR** as an experimental option for handwriting.
- **spaCy / Hugging Face** for NLP and field extraction.
- **Python validation rules** to check extracted fields and flag issues.

### Planned Dataset Workflow

Model training is **not** claimed as completed. The current proposal describes the following data-improvement and evaluation workflow:

**01. DATA**

Prepare synthetic prescription examples with structured fields for medicine, dose, frequency, timing and duration.

**02. PREPARE**

Remove duplicates, standardise labels, create instruction–response examples and exclude real patient data.

**03. ADAPTION**

Use Adaptive Data to review and improve dataset quality and consistency. Explore AutoScientist only if model optimisation is feasible.

**04. TEST**

Compare dataset versions on a held-out set and report extraction accuracy, ambiguity detection and limitations.

The hackathon demonstration is intended to use synthetic cases only. No real patient prescription data is required for the proposed demo.

## 6. Technology Stack

| Area | Proposed Technology | Role in PillBridge |
|---|---|---|
| Frontend | React.js, Tailwind CSS | Web interface for patients, caregivers and reviewers |
| Backend | Python, FastAPI | APIs, workflow control and role-based authentication |
| Printed-text OCR | PaddleOCR | Extract printed prescription text |
| Handwriting OCR | TrOCR (experimental) | Explore handwriting recognition |
| NLP | spaCy / Hugging Face | Identify and organise prescription fields |
| Database | PostgreSQL | Prescription records and review status, with access-controlled storage |
| Hosting | Vercel (frontend), Render (backend/services) | Proposed application hosting |
| Image processing | OpenCV | Prescription image preprocessing |
| Validation | Python rules | Flag missing, uncertain or inconsistent fields |
| Audio | Indic-language text-to-speech | Produce regional-language spoken instructions |
| Reminders | Browser Notifications API | Deliver medication reminders |

These are the technologies proposed in the Round 1 deck; final implementation choices may depend on testing and integration requirements.

## 7. Safety and Privacy

Safety is central to the workflow:

- AI must not invent or change a dose.
- Unclear or missing fields are flagged, not guessed.
- A qualified reviewer must compare the extraction with the original prescription before patient delivery.
- Only approved information can be released to the patient.
- The hackathon demo uses synthetic prescriptions.
- Patient and reviewer roles are separated.
- A real-world deployment would require data minimisation, access restrictions and defined data-retention and deletion rules.

A simulated reviewer used in a demonstration does **not** constitute clinical approval.

## 8. Evaluation Plan

The proposal identifies three core outcome areas. These are evaluation measures for the prototype, not results already achieved.

### Patient Comprehension

Check whether target users can interpret the visual schedule and correctly recall dose timing after hearing the audio.

### Extraction Quality

Measure field-level OCR/NLP accuracy on a labelled test set. Record missing fields, uncertainty flags and reviewer corrections.

### Safe Workflow

Track how often the reviewer corrects or rejects extracted data before approval. Test reminder delivery separately.

The deck leaves cost measurement as **TBD**, to be measured during the prototype stage.

## 9. User Journey

| Stage | Patient / System Experience |
|---|---|
| Upload | Patient or caregiver uploads a prescription image. |
| Extract | OCR and NLP organise the written instructions; uncertain fields are flagged. |
| Review | A qualified reviewer checks the extracted fields against the original and approves, corrects or rejects them. |
| Understand | Following approval, the patient receives a text-free visual schedule, regional-language audio and reminders. |
| Evaluate | The prototype is tested using synthetic cases and a labelled evaluation set. |

## 10. Team

**Team:** 'The Source' Coders  
**Institution:** Amrita Vishwa Vidyapeetham, Chennai Campus  
**Track:** Track 02 – Care for Patients Who Can't Read

| Role | Team Member |
|---|---|
| Team Lead | Kabilan Moovendan |
| Member | Mukesh S |
| Member | Kelvin S A |
| Member | S S Aishwarya |

## 11. Scope and Limitations

PillBridge is currently a proposed concept and prototype plan. The Round 1 proposal does not claim completed model training, measured patient outcomes, clinical validation or production deployment.

Handwriting recognition is listed as experimental. The system requires qualified professional review before any extracted medication information is shown to a patient.

---

*PillBridge — clearer medication instructions, communicated in ways patients can use.*
