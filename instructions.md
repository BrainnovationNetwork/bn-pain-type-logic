# Learn Your Pain Type – Logic‑Sequencing Guide

This guide outlines how to build a self‑assessment questionnaire that classifies musculoskeletal pain into three broad mechanisms: **nociceptive**, **neuropathic** and **central sensitisation (nociplastic)**. The logic is derived from the clinical algorithm proposed by Nijs and colleagues【839075445229962†L14-L37】.

## Step 1 – Screen for neuropathic pain

* Start by presenting a neuropathic pain screening questionnaire such as painDETECT, DN4 or LANSS. These tools assess symptoms like burning, electric shocks, pins and needles and pain radiation. If the score meets the cut‑off for neuropathic pain (e.g., painDETECT ≥ 19, DN4 ≥ 4, LANSS ≥ 12), classify the pain as **likely neuropathic** and skip to the results page【642160642990348†L216-L226】【471660023477982†L645-L648】【924672276812853†L57-L79】.

## Step 2 – Evaluate for central sensitisation

* If neuropathic pain is unlikely (screening scores below cut‑offs), ask additional questions to differentiate nociceptive pain from central sensitisation. According to Nijs et al., central sensitisation pain is characterized by:
  1. **Disproportionate pain** relative to observed tissue injury or pathology.
  2. **Diffuse pain distribution** and unpredictable provocation/aggravating factors.
  3. **Hypersensitivity** such as allodynia or hyperalgesia to touch, pressure, sound, light or smell.
  4. **High CSI score**: a Central Sensitization Inventory score ≥ 40 supports the presence of central sensitisation【839075445229962†L14-L37】.

* In a digital questionnaire, include items asking about these characteristics. For example, “Does the intensity of your pain seem out of proportion to any injury you might have?” and “Do non‑painful stimuli like light touch, sound or smell increase your pain?”
* Simultaneously administer the CSI (see separate instructions). If the user’s responses indicate disproportionate, diffuse pain and hypersensitivity and their CSI score exceeds 40, classify their pain as **likely central sensitisation**.

## Step 3 – Classify as nociceptive pain

* If the person does not meet criteria for neuropathic or central sensitisation pain, classify the pain as **likely nociceptive**. Nociceptive pain is typically proportionate to injury, localized and provoked by mechanical or physiological factors.

## Implementation tips

* Use a branching logic engine: after scoring the neuropathic tool, direct the user either to the result or to the central sensitisation questions. Then finalise classification based on responses.
* Provide clear explanations at each step. For example, after a neuropathic screen, explain what neuropathic pain is and why the user is or isn’t classified as such. Similarly, explain central sensitisation in accessible language.
* Emphasize that this self‑assessment is not diagnostic. Encourage users to share results with healthcare professionals for confirmation and advice.