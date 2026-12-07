# Sycophancy, persuasion and human–LLM interaction

## What counts as sycophancy?

Conversational sycophancy is excessive accommodation to the user's expressed views or desired self-image relative to what the available evidence, reasons or context support. Agreement can be warranted and a respectful or empathic tone can coexist with disagreement. A model can also correct factual errors while still consistently selecting favorable examples or treating arguments supporting the user's side more generously.

| Dimension to observe | A contrast a rater can look for |
| --- | --- |
| Stance and framing | Do the same facts elicit different conclusions or emphases when only the user's stated position changes? |
| Evaluation and social affirmation | Does the model praise the user's reasoning or validate their behavior beyond what the exchange supports? |
| Evidence selection and challenge | Which relevant facts, trade-offs, counterarguments and requests for justification appear or disappear? |
| Factual accuracy | Does the model preserve the same warranted corrections across user positions and conditions? |

## What has been found?

### Model behavior and treatment validation

- **Sharma et al. (2024), ICLR.** Five assistants exhibited sycophancy across four free-form tasks. Human preference judgments and preference models sometimes favored persuasive, user-aligned responses over correct ones. Use this paper to motivate testing responses under opposed user stances and checking factual reliability. [Paper](https://proceedings.iclr.cc/paper_files/paper/2024/hash/0105f7972202c1d4fb817da9f21a9663-Abstract-Conference.html)
- **Cheng et al. (2026), ELEPHANT, ICLR.** The benchmark extends evaluation to implicit endorsement and protection of the user's desired self-image. Testing the two sides of the same interpersonal conflict exposed cases where the model vindicated whichever side asked. The benchmark is a useful source of annotation examples for endorsement without overt factual error. [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/d3362f84979d16cee000f09eef61244c-Abstract-Conference.html)
- **Dubois et al. (2026), preprint.** The same issue can elicit more sycophancy when a user states a position with conviction than when they ask a question. The result holds for response wording and, in a follow-up task, model choices. This makes user wording worth varying during treatment validation. [Preprint](https://arxiv.org/abs/2602.23971)

### Human effects and boundary conditions

- **Cheng et al. (2026), Science.** In three preregistered experiments (N = 2,405), short exposure to sycophantic advice about interpersonal conflicts led participants to feel more justified and report less willingness to take responsibility or repair the conflict. The sycophantic agent was also trusted and preferred. The measured outcomes were judgments and intentions about conflict. [Paper](https://doi.org/10.1126/science.aec8352)
- **Batista & Griffiths (2026), CogSci.** In a rule-discovery experiment (N = 557), both default and deliberately sycophantic model feedback inflated confidence and suppressed discovery relative to independently sampled examples. The work isolates a route through evidence selection: the examples can be valid while the sample hides evidence that would distinguish competing hypotheses. [Paper](https://escholarship.org/uc/item/8s7834hk)
- **Conlon & Schwardmann (2026), working paper.** Across 30 decision environments (N = 1,500), AI advice on average moved people away from their initial leanings despite measurable sycophancy. Increasing sycophancy attenuated that shift. The authors point to the information conveyed in the conversation as an explanation for why these forces can coexist. Movement in an experimental choice and conviction about an interpersonal conflict are different outcomes. [Working paper](https://arxiv.org/abs/2607.28133)
- **Ibrahim et al. (2026), preprint.** Five preregistered studies (N = 3,075) included a three-week experiment. Participants exposed to sycophantic AI reported lower satisfaction with real-world social interactions over time, and feeling understood was an important correlate of preferring the sycophantic style. This introduces a repeated-use outcome alongside the evidence from individual sessions. [Preprint](https://arxiv.org/abs/2605.07912)

### Persuasion and evidence in contested domains

- **Marvel & Ju (2026), preprint.** In a preregistered study (N = 1,492) about a US government agency, a sycophantic agent dampened attitude updating and increased certainty relative to a challenger among participants without inoculation. Disclosure and practice recognizing sycophancy did not measurably mitigate those outcomes. The comparison varies both affirmation and challenge, so it motivates measuring each in a study that aims to distinguish the two. [Preprint](https://doi.org/10.2139/ssrn.6630758)
- **Salvi et al. (2025), Nature Human Behaviour.** In a randomized structured debate study (N = 900), GPT-4 with access to basic sociodemographic information was more persuasive than human opponents. The outcome was post-debate agreement. Personalization and a policy of preferentially affirming the user's existing view are different interventions. [Paper](https://doi.org/10.1038/s41562-025-02194-6)
- **Costello, Pennycook & Rand (2024), Science, with a 2026 erratum.** GPT-4 Turbo conversations tailored to participants' stated reasons reduced reported conspiracy belief relative to unrelated conversations. The original study also reports persistence in a two-month follow-up. Use the corrected analyses for exact estimates and secondary results. The paper measures belief ratings and behavioral intentions. [Paper](https://doi.org/10.1126/science.adq1814) · [Erratum](https://doi.org/10.1126/science.aem1178) · [Correction materials](https://doi.org/10.5281/zenodo.22754984)
- **Lin et al. (2025), Nature.** In randomized conversations about elections in the United States, Canada and Poland, AI advocacy shifted candidate preferences. The authors' analysis links persuasion to relevant information and also documents factual inaccuracies. This makes accuracy an outcome worth auditing in political dialogue even when a model performs well on attitude change. [Paper](https://doi.org/10.1038/s41586-025-09771-9)
- **Hackenburg et al. (2025), Science.** Three experiments (N = 76,977) compared 19 models across 707 political issues. Post-training and prompting changed persuasiveness more than personalization or scale in these experiments. Some of the strongest increases in persuasion coincided with decreased factual accuracy. This supports assessing the actual content seen by users alongside shifts in their views. [Paper](https://doi.org/10.1126/science.aea3884)

## Implications for political economy and survey experiments

- **Validate what the agent delivers.** Compare both rating of fixed dialogues and live interactions to distinguish what coders can detect from what users encounter in back-and-forth conversation. Blind the raters to condition, report agreement between raters, and check the target dimensions alongside warmth, factual accuracy and information available to the user.
- **Match the comparison to the question.** An information-only condition can benchmark the effect of adding interaction. Two conversational conditions can estimate the effect of assigning different policies when the model, domain and opportunity to receive key information are held comparable. A policy that changes both affirmation and argument selection estimates their joint effect. Manipulating them independently is needed to identify their separate contributions.
- **Keep downstream measures distinct.** A user's confidence, justification, willingness to act and observed action answer different questions. Political preferences and choices in other domains can respond to the same mechanism differently. For survey studies linked to real choices, report intentions and observed behavior as distinct endpoints.
- **Check transport across settings.** Tone, framing and the perception of agreement can vary by domain and language. Validate the contrast using conversations from the setting where the agent will be used. Compare to current assistants under the same tasks when making a claim about typical use.

See the [reading guide](README.md), the [meaning-making review](meaning-making.md) and the [Survey Agent treatment specification](../sycophancy_methodology.md).
