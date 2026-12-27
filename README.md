# Context Engineering Lab

[![Interactive preview](preview.jpg)](https://codewithimanshu.github.io/context-engineering-lab/)

[Run the simulator](https://codewithimanshu.github.io/context-engineering-lab/) · [Explore the Build Room](https://codewithimanshu.github.io/codewithimanshu/)

Can a passenger check two bags tomorrow? Keep the question fixed and change the evidence available to a fictional assistant.

## Try it

Download `index.html` and open it in a modern browser. Everything runs offline without a server, model or API key.

| Experiment | Action | Expected result |
| --- | --- | --- |
| Crowded window | Disable the gate notice | The current ticket fits and the answer changes to two bags |
| Conflicting records | Increase the budget to 140 | The assistant still needs clarification |
| Memory only | Add the current ticket and raise the budget to 50 | Memory consumes 20 tokens and the current ticket supplies the answer |
| Old ticket | Add the current ticket | The newer revision wins |

The packer tries checked cards in order, skipping those that exceed the remaining budget. The answer uses matching booking records at the latest included revision. Token costs are illustrative. This is a deterministic teaching tool using fictional travel data.

## Extend it

Edit `cards` to change the label, text, cost, revision and bag allowance. Omit the final two fields for unrelated evidence. Preset selections use zero-based card indices.

If the controls are missing, enable JavaScript and open the downloaded HTML directly. Click any preset to reset the experiment.

[Himanshu Kumar](https://github.com/codewithimanshu) · [LinkedIn](https://www.linkedin.com/in/codewithimanshu) · [Instagram](https://instagram.com/codewithimanshu)

[X](https://x.com/codewithimanshu)
