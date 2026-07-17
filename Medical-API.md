# Medical 

Misery uses the ACE medical API for treatment of a variety of ailments, there is no need to add interactions for medications within Misery since they are already setup within ACE.

---

# Medical Reference Guide:

This page details the configuration values, dosage limitations, and cardiovascular impacts for custom medications handled within ACE.

## Medication Overview 

| Medication | Dose | Max Dose | Pain Reduce | Time in System | Peak Time | Viscosity | HR Adjust (Low / Norm / High) | Effects | Administration | 
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `thrombomodulin` | 1 | 10 | 0 | 900s | 60s | -10 | +2-5 / +3-6 / +4-7 | Radiation Treatment (High), Metabolic increase (High), Pain Increase (High)| Injected |
| `thrombomodulin_Stimpack` | 4 | 10 | 0 | 1800s | 60s | -10 | +2-5 / +3-6 / +4-7 | Radiation Treatment (Very High), Metabolic increase (High), Pain Increase (Very High) | Injected |
| `cocaine` | 1 | 2 | 0.5 | 900s | 60s | 0 | +5-15 / +10-20 / +15-30 | Stimulant (High), Narcotic (High), Metabolic decrease (High), Pain reduction (High)| Intranasal |
| `antibiotic` | 1 | 4 | 0 | 900s | 120s | 0 | +1-2 / +2-3 / +3-4 | Treats infection (High) | Ingested |
| `antidote` | 1 | 4 | 0 | 900s | 60s | -10 | -1-2 / -3-5 / -4-7 | Treats toxicity (High) | Injected |
| `antiparasitic` | 1 | 4 | 0 | 900s | 120s | 0 | +1-2 / +2-3 / +3-4 | Treats parasites (High) | Ingested |
| `caffetin` | 1 | 8 | 0.2 | 900s | 120s | 0 | +2-5 / +3-6 / +4-8 | Treats infection (Low), Pain reduction (Low) | Ingested |
| `caffeine` | 1 | 20 | 0 | 900s | 120s | 0 | +2-5 / +4-8 / +6-10 | Stimulant (Low) | Ingested |
| `charcoalTablets` | 1 | 20 | 0 | 450s | 120s | 0 | +1-2 / +2-2 / +3-3 | Treats toxicity (low) | Ingested |
| `clozapine` | 1 | 2 | 0 | 1200s | 60s | 0 | -2-4 / -4-8 / -6-10 | Treats Psychosis (High) | Injected |
| `clozapineBox` | 1 | 4 | 0 | 600s | 120s | 0 | -1-2 / -3-5 / -4-7 | Treats Psychosis (Low) | Ingested |
| `deconKit` | 1 | 100 | 0 | 400s | 120s | 0 | 0 / 0 / 0 | Radiation protection (Low) | Topical application |
| `electrolyte` | 1 | 8 | 0 | 400s | 60s | +10 | +1-2 / +2-3 / +3-4 | Hydration (High) | Injected |
| `glucose` | 1 | 8 | 0 | 400s | 60s | -10 | +2-4 / +3-5 / +4-6 | Nutrition (High) | Injected |
| `painkillers` | 1 | 4 | 0.35 | 500s | 120s | 0 | -1-2 / -2-3 / -3-4 | Pain reduction (Medium) | Ingested |
| `potassiumIodate` | 1 | 4 | 0 | 500s | 120s | 0 | +1-2 / +2-3 / +3-4 | Radiation Protection (Medium) | Ingested |
| `randomMedication` | 1 | 1 | -2.0 | 900s | 120s | 0 | -5-10 / -6-12 / -7-14 | Narcotic (High), Metabolic increase (High), Toxicity (High) | Ingested |
| `sleepingPills` | 1 | 2 | 0 | 500s | 120s | 0 | -1-2 / -2-3 / -3-4 | Sedative (High) | Ingested |

---

## Incompatible Medications

Mixing the following within a patient's system will trigger adverse reactions:

* **`thrombomodulin` / `thrombomodulin_Stimpack`**
  * Incompatible with: `Epinephrine`, `Adenosine`
* **`cocaine`**
  * Incompatible with: `Morphine`
* **`caffetin`**
  * Incompatible with: `cocaine`
* **`caffeine`**
  * Incompatible with: `cocaine`
* **`clozapine` / `clozapineBox`**
  * Incompatible with: `Morphine`, `glucose`, `electrolyte`, `Epinephrine`, `cocaine`
* **`randomMedication`**
  * Incompatible with: `cocaine`

