# Prompt Logic and Design Rationale

## 1. Role prompting
The prompt assigns the model the role of a professional website copywriter and conversion-focused strategist. This establishes the expected writing perspective and task expertise.

## 2. Clear objective
The output is explicitly limited to three core deliverables: homepage copy, service/product descriptions and CTA sections. This reduces ambiguity and keeps the response aligned with Task 1.

## 3. Context injection
A structured business brief supplies the business type, audience, brand personality, offerings, customer needs and conversion goals. Better context helps the model tailor the copy instead of producing generic text.

## 4. Audience-first writing
The model must identify the audience and customer need before writing. This encourages benefit-led messaging rather than a simple list of business features.

## 5. Structured output
The prompt defines named sections and required components. This makes the output easier to review, compare and transfer into website pages.

## 6. Tone control
The prompt uses the brand personality as a tone guide and explicitly discourages exaggerated language. This supports consistency across homepage, service and CTA copy.

## 7. Constraint-based prompting
The prompt prohibits invented prices, addresses, hours, awards, ratings, testimonials and other unsupported claims. Missing facts must be marked `[BUSINESS TO CONFIRM]`.

## 8. Conversion-focused CTAs
The prompt connects each CTA to a real next step, such as exploring the menu, visiting or contacting the business. It avoids vague or misleading calls to action.

## 9. Quality-control pass
A final checklist asks the model to verify audience fit, clarity, structure, CTA relevance, factual accuracy and readability.

## 10. Reusability
The business brief is a replaceable input. The same master prompt can be adapted for a salon, café, clinic, agency or other local business by supplying accurate business-specific information.

## Prompt testing method
For a practical test:
1. Run the master prompt with the sample brief.
2. Check whether all required sections are present.
3. Check every business-specific claim against the brief.
4. Revise unclear or generic sentences.
5. Record the model used, date, prompt version and any edits made before submission.

## Expected result
A consistent first draft of website copy that is tailored to the supplied business context, organized for website use and safer to review because missing facts are explicitly flagged.
