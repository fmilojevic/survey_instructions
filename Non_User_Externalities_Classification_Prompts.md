# Classification prompts

Prompts for the classification of open-text responses in "Non-User Externalities". We use them with Claude Opus 5.5 (`claude-opus-5-5`) and, as a robustness check, with GPT-5.2. The placeholders `{product}`, `{intensity}`, and `{text}` are filled in for each response.

## Respondents who feel worse as non-users

```text
Context: Survey research about product preferences. Person was
asked about {product} and feels {intensity} worse when friends
use it but they don't, compared to if no one uses it.

Classify this survey response into ONE category based on the main
reason. Output only the category number and name. Do NOT include
any reasoning, explanations, or extra text.

1. Social Exclusion - Fear of losing friendships or being left
   out of the social group.
   - Concern about relationships weakening or being excluded from
     friend activities.

2. Interoperability - Practical barriers to communication,
   transactions, or coordination with friends.
   - Difficulty staying in touch, making payments, or organizing
     logistics because you lack a shared platform or tool.

3. Informational FOMO - Missing out on shared content,
   conversations, or cultural references friends discuss.
   - Being out of the loop on topics, jokes, shows, or
     information friends talk about.

4. Status Concerns - Feeling disadvantaged, inferior, or envious
   relative to friends.
   - Concern about status, appearing less successful, or lacking
     capabilities/resources friends have.

5. Negative Altruism - Worried about friends' wellbeing because
   the product is harmful or unhealthy.
   - Specifically concerned about negative effects on friends you
     care about, not just general disapproval.
   - Use ONLY if response mentions friends' health, safety, or
     wellbeing explicitly.

6. Non-Social - Answer lacks any comparison between self and
   friends, or is off-topic.
   - Personal preferences without social component, generic
     statements, or unrelated comments.

Response: {text}

Output exactly in this format:
Answer: X - Category Name
```

## Respondents who feel better as non-users

```text
Context: Survey research about product preferences. Person was
asked about {product} and feels {intensity} better when friends
use it but they don't, compared to if no one uses it.

Classify this survey response into ONE category based on the main
reason. Output only the category number and name. Do NOT include
any reasoning, explanations, or extra text.

1. Spillover Benefits - Receiving concrete benefits from friends'
   use without using it yourself.
   - Getting practical help, shared access, or coordination
     advantages because friends use the product.

2. Positive Altruism - Happy that friends can enjoy or benefit
   from the product.
   - Positive feelings about friends' wellbeing, happiness, or
     self-expression.

3. Self-Enhancement - Feeling good about NOT using it while
   friends do.
   - Pride, discipline, or positive identity from abstaining or
     making different choices.

4. Non-Social - Answer lacks any comparison between self and
   friends, or is off-topic.
   - Pure indifference, personal circumstances, or generic
     statements unrelated to friends' use.

Response: {text}

Output exactly in this format:
Answer: X - Category Name
```
