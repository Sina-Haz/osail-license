# Reddit Post Drafts

## Version 1: r/opensource

**Title:** OSAIL v1.0 – A new permissive license for the AI era

**Body:**

I've written a new open source license that addresses something MIT and Apache missed: **commercial AI training**. 

MIT and Apache were built for software licensing, not machine learning. They permit unrestricted use as training data — which made sense in 2000, but today means companies ingest your code into billion-dollar models without your consent or involvement.

**OSAIL** keeps everything you love about permissive licenses — free use, modification, distribution, even commercial software sales. But it adds one rule: training a commercial AI model on your code requires a separate license from you.

Non-commercial AI (research, education, personal projects) is always free. You can use ChatGPT/Copilot on your own code. Only commercial AI training — models that make money — requires negotiation with the author.

Violation? All rights terminate automatically. Copyright holder can pursue damages.

**Why this matters:** Open source creators have zero leverage today. A company can vacuum up your code, train a model, sell it for billions, and you're not even mentioned. OSAIL changes that dynamic — not by closing the code, but by making clear that *commercializing training requires permission*.

**The hard part:** Enforcement. Proving a model was trained on your code is expensive. But that's a detection problem, not a license problem. The license itself is clear.

**Link:** https://github.com/Sina-Haz/osail-license

Thoughts? Am I missing something about enforceability or license design?

---

## Version 2: r/MachineLearning

**Title:** OSAIL v1.0 – License restricting commercial AI training use

**Body:**

I've designed a permissive open source license (OSAIL) that restricts commercial AI model training while allowing research, education, and non-commercial use.

**The problem:** Open source licenses like MIT/Apache were not written with AI training in scale in mind. Today, companies routinely ingest open source code into training datasets for models sold as products — no agreement, no compensation, no attribution beyond the original license notice (which is often buried).

**How OSAIL works:**
- Free to use, modify, distribute software commercially ✓
- Free to use AI tools (ChatGPT, Copilot) on your own code ✓
- Free to train non-commercial AI models (research, education) ✓
- **Restricted:** Train a commercial AI model (sold as product or used internally for profit) ✗ — requires separate written license

**For ML practitioners:** If you're training a model for research or a nonprofit, OSAIL code is unrestricted. If you're in industry building a for-profit model, you negotiate with the author. This is intentional — creators should have a say in how their work feeds commercial AI.

**Enforcement:** Obviously hard. Proving training data provenance is expensive. But the license is clear about intent and obligation, which is what matters at a policy level.

**Repo:** https://github.com/Sina-Haz/osail-license

Curious about this from an ML perspective: is this the right lever, or should licenses address training data differently? What would make this workable from a model development standpoint?
