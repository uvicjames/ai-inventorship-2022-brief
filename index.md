---
title: "Executive Brief: AI and Inventorship, An Engineering Perspective on the Current Debate"
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "Executive Brief:  AI and Inventorship: An Engineering Perspective on the Current Debate",
  "author": {
    "@type": "Person",
    "name": "James Bryan Williams"
  },
  "isBasedOn": {
    "@type": "ScholarlyArticle",
    "name": "AI and Inventorship: An Engineering Perspective on the Current Debate",
    "sameAs": "https://doi.org/10.2139/ssrn.4064320"
  }
}
</script>

> **Note:** This is a practitioner and research summary of the full working paper available on [SSRN](https://doi.org/10.2139/ssrn.XXXXXXX).

# AI and Inventorship: An Engineering Perspective on the Current Debate

**Author:** James Bryan Williams
**Date:** March 23, 2022 (SSRN; last revised November 14, 2024)
**SSRN DOI:** [https://doi.org/10.2139/ssrn.4064320](https://doi.org/10.2139/ssrn.4064320)
**Format:** Research brief derived from the law-review manuscript. Footnotes and string cites removed.

---

## Abstract

> The past decade has witnessed a veritable explosion of activity in the field of *artificial intelligence* ("AI"). Patent practitioners and scholars are actively discussing some of the key challenges at the nexus of AI and patent law, reviving debates that started decades ago. Among the most common questions are: (1) whether AI-generated inventions should be patentable; and (2) whether patent systems should allow AI systems to be inventors. Spurred by legal challenges, several countries have recently issued decisions on these issues.
>
> The goal of this paper is to evaluate the literature on AI and inventorship from an engineer's perspective. One of the main themes is that existing legal scholarship has adopted a misleading characterization of AI systems, which, in turn, has led to erroneous policy analysis. Not only are AI systems inaccurately characterized as "robots," but the contemporary discourse fails to recognize that AI systems are, first and foremost, socio-technical software artifacts: they are inescapably modular, subject to a process of continual change, and part of complex feedback loops that include human actors. These characteristics will cause significant problems for any patent regime that broadens the definition of inventorship to include AI systems.
>
> In addition, the legal literature fails to distinguish AI from other computational paradigms (e.g., combinatorial optimization) that are also capable of churning through vast amounts of data. To gain a more accurate understanding of AI and its use in invention, the legal community needs to engage with the various research disciplines increasingly using AI. Instead, the legal community has relied upon a surprisingly small set of motivating examples, along with a much larger amount of speculative futurism. The techniques discussed in the literature are, unfortunately, irrelevant to the resurgence of AI in both industry and academia.
>
> Finally, the legal community needs to examine the implications of AI inventorship for large-scale research projects. Modern research is intensively collaborative. As recent cases amply demonstrate, inventorship in collaborative settings is fraught with difficulty; adding AI inventorship to the mix will make the existing situation worse. In particular, the "single researcher, single AI" scenario is insufficient for grounding policy arguments.

---

## Core Thesis

**The case for AI inventorship rests on a wrong picture of what AI systems are.** Legal scholarship describes AI as "robots" or "genies": discrete, stable, easily identified agents. In practice, AI systems are socio-technical software artifacts. They are modular, constantly changing, copyable across hardware, and run by teams of people who stay "in the loop." Once AI is described accurately, any regime that names AI as an inventor faces problems of identity, collaboration and disclosure that the current debate has not addressed.

The Article makes three high-level criticisms:

1. **Mischaracterization.** AI is described inaccurately and not separated from optimization, simulation and statistics.
2. **Weak evidence.** Claims rest on thought experiments, marketing and methodologists, not independent case studies.
3. **Oversimplified model.** Proposals assume one researcher with one AI; high-value research is collaborative.

The scope is U.S. patent law, viewed by a practicing machine learning (ML) engineer with legal training.

---

## Technical Foundations

### Machine learning is search over parameters

**Nearly every ML method searches a very large parameter space for values that minimize an error function.** Training produces a *model*: a data structure plus learned parameters, such as regression coefficients or network weights. This is true whether the learning is supervised, unsupervised, semi-supervised or reinforcement learning.

### History shows the literature's examples are off the main path

**The current boom in AI comes from deep neural networks and GPU hardware, not from the techniques legal scholars cite.** The "AI summer" began with a deep network winning ImageNet in 2012. Genetic algorithms (1960s–70s) and genetic programming (1980s) played no part in it.

---

## Doctrinal Analysis

### AI-assisted invention is already patentable

**Section 103 already allows inventions made with computational search, so AI used as a tool is not a problem.** Under 35 U.S.C. § 103, patentability "shall not be negatived by the manner in which the invention was made," which courts read as rejecting the "flash of genius" test. *Allegheny Drop Forge v. Portec* accepted computerized search and methodical exhaustion of alternatives. Regression, support vector machines, linear programming, neural networks and metaheuristics are all optimization, so they fall under the same approval.

### Current law requires human inventors

**Both the statute and the case law limit inventorship to natural persons.**

- **Statutory text.** Sections 100(f)–(g), 101, 102, 103 and 115 speak of an "individual," "whoever" or "person" and require an oath.
- **Conception.** *Burroughs Wellcome v. Barr Labs* defines conception as a "mental act." *University of Utah v. Max-Planck* holds that only natural persons can perform that act. *Beech Aircraft v. EDO* holds that a corporation cannot be an inventor.
- **Definite and permanent idea.** In *Sewall v. Walters*, the person who set the design parameters was the inventor, and the person who built the device within those parameters was not. If an AI optimizes within a framework a human designed, the human is the natural inventor and the AI is the tool. A trained model is also a set of millions of real-valued weights, which is hard to describe as a "definite" idea.

### DABUS

**The USPTO rejected the DABUS applications for naming no human inventor.** Commentators rarely examined the applicants' technical claim that DABUS recognized the "novelty and salience" of its outputs.

---

## Critique of the Literature

### Reliance on fringe techniques

**Legal scholarship keeps returning to two marginal examples: genetic algorithms or programming, and Thaler's Creativity Machine.** Job postings, interview materials and best-paper awards at major AI conferences show no demand for genetic methods. After more than 30 years, industry would be using them heavily if they were powerful invention engines.

### Questionable evidence

**The literature relies on three weak kinds of evidence:**

- **Thought experiments,** such as "Hal" and deep-space robots: speculative futurism presented as urgent policy.
- **Marketing material,** such as IBM Watson copy, cited without scrutiny.
- **Statements by methodologists,** who have a stake in their techniques and no patent training.

Peer-reviewed work in aeronautics and drug discovery says human expertise remains essential. Legal scholars have not consulted it.

### Technical errors

**The literature makes basic mistakes.** It conflates genetic algorithms with genetic programming, misattributes quotations, cites a source saying genetic algorithms cannot take large inventive steps as if it supported AI inventorship, and treats multi-threading as a special AI capability.

---

## Engineering Analysis

### AI cannot be cleanly separated from ordinary computation

**Advocates have not explained what turns optimization into something that deserves inventorship.** If superhuman data processing were enough, fluid simulation, finite element analysis and regression software would all qualify. As things stand, branding decides: a biologist running a regression in a statistics package is the inventor, but the same regression in a product labeled "AI" might not leave her one.

### AI systems are software systems

**Four properties of real AI systems undermine the "robot" model:**

| Property | Engineering reality | Inventorship consequence |
|---|---|---|
| Modularity | Systems are assembled from libraries, frameworks and databases, and use transfer learning | No single artifact is "the" AI |
| Mobility | Containerized workloads move across cloud hardware | Hardware ownership is incidental |
| Replicability | Code, data and models can be copied exactly | The same "inventor" can exist in several places at once |
| Evolvability | Dependencies, data and algorithms change continuously | Identity over time cannot be determined |

### AI systems are socio-technical

**Humans are built into AI systems, not outside them.** Engineers select and clean data, choose algorithms, set validation and track model drift; much of this is tacit knowledge that can matter more than the algorithm. Even DABUS fits: Thaler set three of deep learning's four "control knobs" (architecture, training algorithm, dataset).

---

## Taxonomy of Policy Arguments

**Advocates' arguments fall into three groups:**

- **Incentive:** it would encourage innovation. Critics reply that incentives do not motivate software.
- **Necessity:** inventions from superhuman-scale data need a non-human inventor.
- **Logistical:** it would prevent misnaming and give accurate public notice.

---

## Troubling Implications

### Identifying "the" AI

**Every proposed holder of inventorship fails under realistic scenarios.** The candidates are the AI itself, its owner, the hardware owner, the data operator and the programmer. The Article tests them against five scenarios:

- **Ship of Theseus:** the system's hardware, libraries, data and algorithm are all replaced over five years.
- **Branched development:** a fork of the code evolves in parallel with the original.
- **IP infringement:** a misappropriated component is embedded in the system.
- **Multiple instantiation:** two companies run the same open-source stack on the same data.
- **Cloud infrastructure:** the hardware owner is a cloud provider.

These problems are structural. Modularity and the separation of software from hardware will last even if AI comes to "write its own code."

### Collaborative research

**Joint inventorship is already hard to determine, and AI inventorship would make it harder.** *Dana-Farber v. Ono* and *Vanderbilt v. ICOS* show that partial contributions over time, including shared data, can support joint inventorship under § 116, with no clear lower limit. The set of inventors also shapes the scope of prior art. Making software artifacts and their suppliers possible inventors would add uncertainty and burden already slow material transfer and cross-licensing agreements.

### Trade secret conflict

**To name "the" AI, an applicant would have to disclose its most valuable secrets.** Algorithms are easy to replace; training data and ML engineering methods are long-lived advantages usually held as trade secrets. Forcing a choice between patent and trade secret discourages disclosure, against the patent system's purpose.

---

## Failure Modes and Prescribed Responses

The Article is mainly a critique. It defends the current human-inventor regime and sets a higher bar of evidence before any reform. It does not propose a new statutory scheme. The table below maps each failure mode to the response the Article prescribes.

| Failure mode | Legal/contractual locus | Article's prescribed response |
|---|---|---|
| "Robot" framing hides modularity and change over time | Who the inventor is; patent application disclosures | Analyze AI as a socio-technical software artifact before drafting any rule |
| No line between AI and ordinary computation | Scope of eligible "inventors" | Advocates must identify the "something more" beyond optimization or statistical inference |
| Thin, interested evidence | Justification for reform | Run independent case studies with scientists who use AI as a tool, and treat vendor and methodologist claims skeptically |
| AI optimizes within a human-set design | Conception under *Sewall v. Walters* | Treat the experiment designer as the inventor and the AI as the tool |
| Unclear identity of "the" AI (forks, copies, cloud) | Ownership, assignment, licensing | Keep inventorship tied to natural persons; none of the five candidate holders survives the scenarios |
| Joint inventorship cascades from shared software, data and models | § 116 joint inventorship; prior art scope; MTAs | Do not add non-human inventors to collaborative settings that are already high-risk |
| Required disclosure of data and engineering methods | Trade secret vs. patent | Recognize the tradeoff; keeping the status quo preserves trade secret protection |
| Lack of technical literacy in scholarship | Peer review; policy analysis | Collaborate with engineers, train in ML basics, and have law journals push back on genetic-algorithm-based arguments |

---

## Conclusion

**The advocates of AI inventorship have not met their burden.** The wave of computational invention Plotkin predicted in 2009 has not arrived. Every part of the patent system, from oaths and consent to file to derivation proceedings, assumes human inventors. Changing that should wait for careful, skeptical case studies of how AI is actually used in invention.

---

## BibTeX

```bibtex
@misc{williams2022aiinventorship,
  author       = {Williams, James Bryan},
  title        = {{AI} and Inventorship: An Engineering Perspective on the Current Debate},
  year         = {2022},
  month        = mar,
  day          = {23},
  howpublished = {SSRN Electronic Journal},
  note         = {SSRN Working Paper No. 4064320; last revised November 14, 2024},
  doi          = {10.2139/ssrn.4064320},
  url          = {https://ssrn.com/abstract=4064320}
}
```


