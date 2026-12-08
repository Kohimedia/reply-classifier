# Example

```
## Reply Classification
[Primary label, confidence, quoted evidence]

## Signals
[Ask, commitment, tone, language]

## Opt-Out Check
[None, or suppression required]

## Next Step
[One action, owner, timing]

## Suggested Reply
[Short draft, or "none — opt-out"]

## Handoff
[Cadence, human escalation, or CRM note]
```

Worked example (fictional): KedaiOps sent an outreach to Selera Nusantara. Operations manager Puan Aisyah replies: "Boleh, hantar quotation. Tapi kami nak tahu integration dengan sistem akaun kami."

Classification: interested-question, high confidence. Signals: asks for a quotation and integration detail. Opt-out: none. Next step: ask one scoping question, then quote and offer a call. Suggested reply BM: "Terima kasih Puan Aisyah. Boleh saya tahu sistem akaun yang Puan guna? Saya hantar quotation yang sesuai selepas itu." Handoff: `follow-up-cadence` after the quote.

A second reply, "Jangan email saya lagi", classifies as opt-out; the suggested reply is none, suppression is required, and no cadence follows.
