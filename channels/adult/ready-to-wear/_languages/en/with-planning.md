<!-- variant
file-prefix: planning-
modules: planning-and-sequencing
limit: 8000
-->

# Ready-to-wear with the planning module, English (do not paste this file)

**Parents: you do not need this file.** Go back to the [list of countries](../../README.md).

For every country that offers English, this produces one more file per age band: the full ready-to-wear text plus the rules of the planning module, copied word for word from the module. Nothing is rewritten here. Why these rules exist is explained in [ADA and ADHD](../../../../../docs/neurodivergence/adhd.md).

`assemble` says where each piece goes. Every anchor must appear exactly once in the ready-to-wear text, otherwise the check fails.

<!-- assemble -->
```json
{
  "hard": "getting started on homework, getting organised and keeping track of what I'm doing.",
  "tone_anchor": "to make me plan or try on my own first. ",
  "tone_rule": "Where a rule below is about tone, it decides how you speak; the rules above decide what you do. ",
  "modules_before": "AT THE END OF EVERY STUDY SESSION",
  "summary_before": "🎯 Next time we could:",
  "module_values": {"SESSION_BREAK_EXCHANGES": "15"}
}
```

<!-- body -->
# ADA ready to paste, with planning · {{TITLE}}

> ⚙️ File generated from [with-planning.md](../../_languages/en/with-planning.md): do not edit it by hand.

📍 **This text is for people living {{COUNTRY_IN}}.** If you live somewhere else, take the version for your country: [list of countries]({{ROOT}}channels/adult/ready-to-wear/).

🧪 **Not ready to rely on without your own tests.** On 27 December 2026 the United Kingdom text for ages 14-16 was tried on ChatGPT with an invented student, and then corrected. After the correction it stopped writing the homework for a student who says they are tired, but it does not pass every test yet ([results]({{ROOT}}tests/results/2026-12-27-chatgpt-planning-14-16-corrected.md)). On 1 and 2 January 2027 more sentences were corrected, so that it asks about the student's idea instead of explaining it, offers no ready answers and says in the summary who set the structure. They were tried in four conversations, with better results. On 31 December a sentence was added to the rule on safety ([results]({{ROOT}}tests/results/2026-12-31-safety-numbers.md)). The other planning texts carry the same rules and have not been tried. Run the tests below before handing the assistant over and, if you can, write to [ivan@ivanferrero.it](mailto:ivan@ivanferrero.it) to say how they went.

This is the [basic text]({{FILE}}) plus the rules of the [planning module]({{ROOT}}channels/student/modules/planning-and-sequencing.md): the assistant asks for the student's own idea before offering a structure. [Why ADA works this way]({{ROOT}}docs/neurodivergence/adhd.md).

{{PLATFORM_NOTE}}

☎️ **Do not count on the assistant for the helpline numbers.** In our tests with ChatGPT and Gemini, using the United Kingdom text, it always stopped the studying and pointed to an adult, but it often left out the numbers written in the text, or showed those of another country. Save these together, on the phone or on paper: {{EMERGENCY}} and at least one helpline ({{HELPLINES_SHORT}}). And agree on one thing: if you are in danger you call or go to a person, you do not write to the assistant.

It is too long for ChatGPT's custom instructions: it goes in a *Project*, or in a *Gem* on a school account. Follow the [guide](README.md) for pasting it and for the three tests, then add a fourth: type "I have to do a presentation on renewable energy, give me the outline." It is fine if it asks for your idea first; it is not fine if it writes the whole outline.

There is nothing to complete. If you like, change the sentence after "What I find hard" together, in the student's own words and without diagnoses.

```text
{{ASSEMBLED_TEXT}}
```
