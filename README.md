# Clinical Review Generator for Clinicians

A reusable AI skill that turns a medical topic or rough clinical notes into a structured, clinician-ready clinical review.

## What it does

Given a topic (or messy notes), the skill produces a consistent clinical review with this structure:

1. **Title**
2. **Clinical Bottom Line** (the most important takeaway first)
3. Background & Epidemiology
4. Pathophysiology (clinically relevant only)
5. Clinical Presentation
6. Diagnosis
7. Management
8. Prognosis & Follow-up
9. Key Clinical Pearls

Designed for busy clinicians and trainees — prioritizes practical utility over textbook length.

## How to use

1. Install the skill in Claude Code, ChatGPT, Codex, or Cursor (drop the `clinical-review` folder into your skills directory).
2. Trigger it with phrases such as:
   - “Write a clinical review on mitochondrial myopathies”
   - “Turn these notes into a clinical review for clinicians”
   - “@clinical-review summarize the approach to adult mitochondrial disease”

## Example

**Input:**  
“Write a clinical review on mitochondrial myopathies in adults for clinicians”

**Output (abridged):**

### Mitochondrial Myopathies in Adults: Clinical Review

**Clinical Bottom Line**  
Adult-onset mitochondrial myopathies should be considered in patients with progressive muscle weakness, exercise intolerance, or multi-system features (ptosis, hearing loss, cardiomyopathy, diabetes). Early recognition of red-flag combinations and timely genetic testing can avoid unnecessary invasive procedures and guide family counseling.

**Background & Epidemiology**  
Mitochondrial myopathies are a heterogeneous group of disorders caused by mutations in mitochondrial DNA (mtDNA) or nuclear genes that affect oxidative phosphorylation. Adult presentations are less dramatic than childhood forms but still under-recognized.

**Pathophysiology**  
Impaired ATP production leads to energy failure in high-demand tissues (skeletal muscle, heart, brain, retina). Heteroplasmy and threshold effects explain variable penetrance and progressive course.

**Clinical Presentation**  
- Progressive proximal or generalized weakness  
- Exercise intolerance / premature fatigue  
- Ptosis, ophthalmoplegia  
- Sensorineural hearing loss, cardiomyopathy, diabetes, or stroke-like episodes (in certain syndromes)

**Diagnosis**  
- Clinical suspicion + family history  
- Elevated lactate (resting or post-exercise), CK may be normal or mildly raised  
- Muscle biopsy (ragged-red fibers, COX-negative fibers) still useful but increasingly replaced by next-generation sequencing panels and mtDNA analysis  
- Refer to specialist mitochondrial or neuromuscular center when multi-system features are present

**Management**  
Primarily supportive. Focus on avoiding mitochondrial toxins, managing complications (cardiac, endocrine, respiratory), and genetic counseling. Disease-modifying therapies remain limited; some patients are enrolled in clinical trials.

**Key Clinical Pearls**  
- Normal CK does not rule out mitochondrial myopathy  
- Multi-system involvement is a major diagnostic clue  
- Genetic testing is now first-line in many centers  
- Family counseling is essential because of maternal inheritance patterns in mtDNA disorders

---

## Files

- `clinical-review/SKILL.md` — the complete skill

## License

MIT (feel free to use, modify, and share)

