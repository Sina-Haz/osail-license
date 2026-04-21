# I wrote a new open source license because MIT and Apache weren't built for the AI era

---

## The Problem

Open source licenses are broken for the AI age. MIT and Apache 2.0 were designed when software was software — binaries, libraries, source code you compiled and ran. They assumed that if you shared your code, the worst thing that could happen was someone else selling a closed-source version of it.

Today, the worst thing that can happen is much more valuable: someone ingests your code into a model worth billions of dollars and sells access to it as a service. And the license you chose? Permits it completely.

This isn't theoretical. Companies train LLMs and diffusion models on open source code without asking. They don't need permission under MIT. They don't need to ask under Apache 2.0. The license says "use this however you want," and AI training counts as a use.

For the original author, this is a raw deal. Your code helped build something valuable, and you have zero leverage to negotiate. You can't relicense it. You can't ask for attribution beyond what the license already requires. You can't claim a stake in what was built.

---

## The Solution: OSAIL v1.0

I built **OSAIL** (Open Source AI-Aware License) to keep permissive licensing but add one boundary: **commercial AI training requires permission**.

Here's what OSAIL permits:
- ✓ Use the code however you want (commercial or otherwise)
- ✓ Modify and distribute it
- ✓ Sell software built with it
- ✓ Train non-commercial AI models (research, education, personal projects)
- ✓ Use AI tools like ChatGPT or Copilot on your code

Here's what it restricts:
- ✗ Training a commercial AI model (one sold as a product or used to reduce costs in a for-profit business) without a separate written license from the author

If you violate that restriction? All rights terminate. The copyright holder can sue for damages, disgorgement of profits, even injunctive relief.

---

## Why This Matters

**For creators:** You maintain a negotiation point. A company can't just vacuum up your code and train a $10B model in secrecy. They have to talk to you. You might say yes (and get paid), say no (and they use something else), or negotiate terms. You have agency.

**For researchers:** Non-commercial AI training is totally free. You can train models for academic papers, educational projects, personal experiments — no licenses needed. OSAIL doesn't restrict science.

**For companies:** You have a clear boundary. If you're building commercial models, you know which OSAIL code you can't use without asking. You can pay for a license, find alternatives, or simply use it under OSAIL's non-commercial provision if that fits your use case.

---

## How OSAIL Differs From Existing Alternatives

**CC-BY-NC-SA:** Restricts commercial use of the work itself (software), which is too broad. OSAIL permits commercial software; it only restricts AI training.

**OpenRAIL (Responsible AI Licenses):** Designed for AI models and datasets, not source code. OSAIL is built for code repos that might be used as training data.

**SSPL:** Requires you to open-source everything you build with the software, which is restrictive. OSAIL doesn't require that — you can build closed software, sell it, modify it freely. You just can't train a commercial AI model on it.

---

## How to Adopt OSAIL

1. Copy the license file to your repo root as `LICENSE.md` or `LICENSE`
2. Fill in `[Year]`, `[Full Legal Name]`, and `[Your Jurisdiction]`
3. Add a note to your README mentioning it's OSAIL-licensed

That's it. Any current or future code in your repo is protected.

```markdown
Copyright (c) 2026 Your Name

Licensed under OSAIL v1.0. See LICENSE.md for details.
```

---

## The Hard Questions

**Is this enforceable?** Probably less enforceable than copyright as a whole, since proving whether your code was in a training set is expensive. But the license makes intent clear and creates obligation. Whether enforcement happens is a separate problem — and honestly, the same is true of copyright generally.

**Will companies respect it?** Some will, some won't. But it's better than having zero leverage today.

**Is this the right approach?** I don't know. There might be better models (collective licensing, training data registries, etc.). But this is a start, and it's free for anyone to adopt.

---

## Next Steps

Check out the repo: https://github.com/Sina-Haz/osail-license

Read the full license text (it's detailed about what counts as commercial AI use and what doesn't).

If you use OSAIL for your projects, star the repo and let me know — community adoption is what makes this meaningful.

If you see problems with it, open an issue. If you think there's a better approach, I want to hear it.

Open source creators deserve a say in how their work feeds commercial AI. OSAIL is one way to claim that voice.
