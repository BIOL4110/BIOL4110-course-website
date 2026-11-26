# BIOL 4110 End-of-Course Self-Reflection


## Overview

On your own, you will write a 1,000–1,500 word reflection on how your data science skills and your confidence grew in BIOL 4110, and where you want to take them next. You will answer five guided prompts, using specific work from the course as evidence. The reflection is worth 20 points (10% of your final grade) and is due on Dec 11, 2026, in your coursework repository.

This assignment is graded on how deeply and honestly you reflect, not on how much you already knew or how polished your code is.

**No use of generative AI is allowed for this reflection, at any stage.** This includes brainstorming, outlining, drafting and editing. Every word must be your own. Suspected AI use is handled as described in the [Artificial Intelligence Policy](group-projects.md#artificial-intelligence-policy).

By the end of the reflection, you should be able to:

1. Describe how your R and data science skills changed this term, backed by specific evidence from your own work.
2. Reflect on how your confidence in working with code and data changed, and what shaped that change.
3. Analyze how you got past a specific obstacle and which learning strategies worked for you.
4. Explain why core practices like tidy data, reproducible scripts and careful data handling matter for ecological research.
5. Connect what you learned to your own questions, and set a concrete goal for what to learn next.

## Reflection prompts

Answer all five required prompts, using each prompt title as a heading. **Prompt 2 is the heart of this reflection, so give it the most attention.** The guiding questions are there to get you started, so you don't need to answer every one.

### 1. Where you started and where you are now

- Think back to the first week. How comfortable were you with R, writing code and working with data?
- Pick one specific task you can do now that you couldn't do then, such as reshaping data with `pivot_longer()`, reordering factor levels with `fct_reorder()`, building date-times with `make_datetime()` or layering a `ggplot()`.
- Include a short code snippet (10 lines or fewer) that shows this skill. The code doesn't count toward your word count.

### 2. Building confidence

- Think back to the first time you opened RStudio or saw red error text in the console. How did you feel about working with code and data then, and how do you feel now?
- Describe one or two specific moments when your confidence grew or took a hit. What happened, and why did it affect you the way it did?
- What helped you build confidence? For example, seeing errors Joey made in class during live coding sessions, working through the "Your turn" exercises, helping or getting help from classmates, or finally getting a stubborn piece of code to run.
- Do you now see yourself as someone who can code and work with data? If not yet, what would help you get there?
- What still feels intimidating, and why?

### 3. A time you got stuck

- Describe a specific moment when you got stuck: an error message, a dataset that wouldn't cooperate, or a concept that didn't click. How did it feel in the moment?
- What did you try? For example, you might have read the help files or the error message line by line, asked a classmate or TA, posted on Slack, or used an AI tool.
- What finally worked? What will you do first the next time you're stuck?

### 4. Thinking like an ecological data scientist

- Choose one idea from the course that changed how you think about ecological data. Examples include tidy data, reproducible scripts instead of point-and-click edits, recording dates in ISO 8601 format, plotting before modelling, and handling missing values openly.
- Why does this idea matter for ecological research in particular?
- Give a concrete example of what could go wrong without it, such as a silent `NA`, a misread date, a wrong time zone or an analysis no one can reproduce.

### 5. Looking ahead

- Describe a real situation where you expect to use what you learned: a thesis or independent project, another course, a co-op or job, or a dataset you care about. Name the data, the question and the skills you would use.
- Set one concrete goal for what to learn next, with a timeframe and a resource. For example: "By the end of February, I'll work through the iteration chapter of *R for Data Science* using my own field data."
- What will help you keep building your confidence once this course is over?

### 6. Optional: learning with AI tools

- How did you use AI tools like ChatGPT, Copilot or Claude while learning R? If you chose not to use them, why not?
- When did they help you understand something, and when did they get in the way? Did they make you more or less confident in your own skills?
- This prompt counts toward your word total and can strengthen your answers to Prompts 2 and 3. Skipping it costs no marks.

## Submission requirements

Submit your reflection in your coursework repository by Dec 11, 2026. The version in your repository at that time is the one graded.

- [ ] **1,000–1,500 words** total, not counting headings or code. State your word count at the top.
- [ ] Each **prompt title used as a heading**, in order.
- [ ] At least **two specific pieces of course work** named, such as a worksheet, an in-class activity, a "Your turn" exercise or a script. For example: "In the Class 10 factors activity, I…"
- [ ] At least one **code snippet** of 10 lines or fewer in Prompt 1, in a fenced R code block (see the example below).
- [ ] Written in the **first person**. This is your experience, so "I" is expected.
- [ ] Saved in your coursework repository as a **Markdown file**, such as `reflection.md`. If you write it in R Markdown or Quarto, commit the rendered `.md` too so it displays on GitHub.
- [ ] A **link to your reflection in your repository's README**. Commit and push both by the due date.
- [ ] An **AI Declaration Statement** at the end of your reflection, confirming that no generative AI was used at any stage of writing it.

**Formatting your code snippet.** Put three backticks and `r` on the line before your code, and three backticks on the line after. In your `.md` file it looks like this:

````markdown
```r
penguins %>%
  mutate(species = fct_infreq(species)) %>%
  ggplot(aes(x = species)) +
  geom_bar()
```
````

You don't need any outside sources. If you cite any, use one consistent format.

## Self-reflection rubric (/20)

The reflection is scored on five criteria worth 4 points each, for a total of 20 points. Prompt 6 is optional and not scored on its own, but it can count as evidence for Criteria 2 and 3.

| Criterion | Exemplary (4) | Proficient (3) | Developing (2) | Beginning (0–1) |
| --- | --- | --- | --- | --- |
| **1. Evidence of skill growth** (Prompt 1) | Clear before-and-after contrast built around one named skill. The snippet shows that skill, and a sentence explains what the code does. | Names a specific skill and includes a snippet, but the contrast or the explanation of the code is thin. | Growth is described only in general terms ("I got better at R"). The snippet is missing, unexplained or unrelated. | Little or no description of growth, and no code. |
| **2. Reflection on confidence** (Prompt 2) | Traces how their confidence changed, or didn't, through specific moments. Considers what shaped it and is candid about what still feels hard. | Describes a change in confidence with at least one specific moment, but says little about what caused it. | Only general statements ("I feel more confident now"), with no specific moments or causes. | Missing, or a single sentence. |
| **3. Reflection on a challenge** (Prompt 3) | Describes a specific obstacle, how it felt and the strategies tried, including failed ones. Draws a lesson about how they learn that they can use again. | Specific obstacle and what worked, with limited insight into why it worked or what they'd do next time. | The obstacle is vague, or strategies are listed without any reflection on them. | Missing, or says nothing was challenging without explaining. |
| **4. Ecological data science and next steps** (Prompts 4–5) | Explains a principle accurately with a realistic ecological example of what goes wrong without it. Names a concrete future use and a specific goal with a timeframe and a resource. | Both prompts answered, but the link to ecology or the plan ahead is generic. | The principle is partly inaccurate or has no example, or the goal has no timeframe or resource. | One or both prompts missing or inaccurate. |
| **5. Specificity and communication** (whole reflection) | Refers to at least two pieces of course work, stays within 1,000–1,500 words, uses the prompt headings, and reads clearly with few errors. | Meets the requirements with minor lapses, such as only one course reference, a word count slightly out of range or a few errors. | Few course references, a word count well out of range, or organization and errors that get in the way of reading. | No course references, hard to follow, and most requirements not met. |

## Tips

- **Start with your old scripts.** Open your first in-class script next to a recent one. The difference between them is often your best evidence for Prompts 1 and 2.
- **Be specific.** "`factor()` silently turned `"large "` into `NA` because of a trailing space" tells the reader far more than "I struggled with factors."
- **Honesty earns marks.** A candid account of confusion scores higher than a polished claim that everything was easy.
- **There's no right amount of confidence.** You won't lose marks for saying you still feel unsure. What counts is how carefully you reflect on why.
- **Make it yours.** Only you can describe your experience, so write it yourself, in your own voice, without generative AI.
