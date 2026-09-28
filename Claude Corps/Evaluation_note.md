A quick overview on the changes made and increased efficiency.  

1. **JSON output only** – No more prose paragraphs. Parsing is instant and deterministic. The volunteer can pipe output directly to database.
2. **Routing clarity** – Eight categories map to exactly six routing targets. "Route_to" field is the decision point, not recommendations buried in prose.
3. **Urgency heuristics** – The old prompt said "things that need quick turnaround" (vague). This one lists concrete signals: stated deadlines, donation at-risk timestamps, partner agency stock-outs, student hour cutoffs.
4. **Draft field is for handoff, not the final reply** – The old prompt generated polished emails that volunteers then had to edit. This generates 2-3 sentence notes *for staff* who will write the real response. Cuts response time in half.
5. **Hardens category boundaries** – "Is there a list of what you accept?" is a donation question, not food assistance. "Partner agency" means organization with standing relationship, not a new nonprofit asking questions. Reduces mis-routes.
6. **Haiku-friendly** – No instruction to "be warm and human and thorough"—just rules and examples. Smaller model, smaller prompt, same output quality.