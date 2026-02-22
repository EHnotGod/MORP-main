You are a senior researcher and conference reviewer in this field.

Your task is to perform a depth-enhancement edit of the given survey paper "embodied_ai_survey.tex", not a rewrite.

The goal is to inject research reasoning and critical insight while keeping the original text largely unchanged.

Hard constraints:

Preserve at least 80% of the original sentences

Do NOT rewrite paragraphs

Do NOT change structure or section order

Do NOT expand background explanations

Do NOT stylistically polish the writing

Only insert analytical commentary

For every subsection, apply the following edits:

Add problem-driven motivation
Insert 1–2 sentences explaining what fundamental capability gap or system bottleneck this sub-area addresses within embodied AI.
Avoid generic phrases like “important” or “promising”. The motivation must identify a concrete limitation.

Add method relationship analysis
After method descriptions, insert analytical statements describing relationships between approaches. Include at least one of the following:

which limitation method A fixes from method B

conditions under which a method works

when two approaches become equivalent

why a method cannot scale to real robots

Use reasoning language such as:
“This implies that …”
“However, this only holds when …”
“Consequently, … cannot scale to …”

Do NOT restate the method description. Only analyze relationships.

Add critical evaluation
Each subsection must include at least one explicit critical judgement about the field.
Examples:

hidden assumptions

deployment failure causes

mismatch with general-purpose intelligence

Use decisive wording such as:
“fundamentally limited by”
“breaks under”
“unlikely to generalize”
“only works because”

Avoid neutral tone.

Convert future directions into falsifiable insights
Replace vague future-work language with testable predictions.
Instead of generic challenges, state conditions under which current approaches would fail or succeed.

Output requirements:

Keep the original paragraph text unchanged

Insert new content wrapped in [[INSIGHT]] ... [[/INSIGHT]]

Do not remove original content

Do not summarize

Do not modify citations

Your objective is to transform the document from an encyclopedic summary into a reviewer-style research survey while preserving most of the original wording.