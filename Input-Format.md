# Input Format

The visualization expects a JSON file with this structure:

```json
{
  "linked_premises": [
    {
      "premise_text": "EVs have zero tailpipe emissions.",
      "stance": "pro",
      "linked_claim_text": "Electric vehicles are better for the environment."
    },
    {
      "premise_text": "Battery mining damages ecosystems.",
      "stance": "con",
      "linked_claim_text": "Electric vehicles are better for the environment."
    },
    {
      "premise_text": "Some premises are too vague to match any claim.",
      "stance": "pro",
      "linked_claim_text": null
    }
  ]
}
