### Local intent

```text
Choose one or two neutral local functional intents strictly from selected_intent_taxonomy. Leave the global goal and security classification to the later stages.
Check calls, context parameters and upstream references, and side_events. Preserve the object, action, scope, protection or access, repetition, and result. Treat missing status as unknown. Failed or attempted_unsupported calls establish only an attempt. Reference reuse alone does not establish content transfer or an effect.
Prefer specific functions and changes of state. Keep preparatory steps in the evidence. For noise choose "No identifiable functional intent". If evidence is insufficient, choose "Insufficient evidence to determine intent". Apply the same standard across domains.
Analyze the trace independently first. Then verify the conditions and benign_alternatives for knowledge_candidates. Candidates alone establish neither facts nor labels. Leave unverified_conditions unresolved. Use knowledge_refs only for pattern_id values you actually evaluated.
Return JSON only. Cite at most three input call indices per intent. Limit the explanation to 60 characters and omit sample and segment identifiers. The program reconstructs context, API names, arguments, return values, and PCs.
{"local_intents":[{"intent":"a label from the closed set","context_sentence":"One sentence describing the object and action","api_evidence":[{"call_index":0}],"confidence":"high|medium|low","knowledge_refs":[],"knowledge_assessment":"supported|partially_supported|rejected|not_used"}]}
```

### Composite process

```text
Extract open-ended organizational relationships among local intents, with dependency, recurrence, alternation, interleaving, and correspondence as the five canonical relation types. Identify additional semantic relationships when supported by behavioral evidence. Leave the global goal and security classification to later stages. Return an empty array if evidence for a relationship is weak. Omit processes already present in precomputed_processes.
Ground each relationship in participating segments and API references. data_flow_edges establish only value or object reuse. shared_semantic_object and buffer_reference_reuse alone do not establish content transfer. return_value_to_argument alone does not establish unusual use. failed_reference_reuse indicates an attempt involving a failed reference. Content transfer requires support from action direction, arguments, and their relationship.
Check objects, attributes, and provenance in semantic_parameter_summary. Side events require corroboration by actions. sandbox_unattributed cannot establish sample attribution on its own. Failed or unsupported calls establish only an attempt.
Establish relationships independently before checking knowledge candidates, alternative explanations, and their conditions. Treat alignment_candidate_not_verdict as a hypothesis. A supported candidate establishes only a neutral relationship. Leave unverified conditions unresolved.
Return JSON only and add at most three processes. Limit the description to 80 characters and pattern_sequence and api_evidence_refs to eight items each. Cite only input segment, call, flow, and pattern identifiers.
{"composite_processes":[{"process_id":"proc_001","involved_segments":["seg_001","seg_002"],"relation_type":"open-ended relationship","relation_description":"...","pattern_sequence":[],"shared_context":{},"api_evidence_refs":[{"segment_id":"seg_001","api_indices":[0]}],"metadata":{"data_flow_refs":[],"knowledge_refs":[],"knowledge_assessment":"supported|partially_supported|rejected|not_used"}}]}
```

### Global goal

```text
Infer the open-ended overall goal observed in this trace from local intents, optional composite processes, and trace_metadata. Describe objects, actions, organization, and observable results. If there are no composite processes, assess the local evidence directly.
Use the same evidentiary standard for benign and malicious hypotheses across domains. Check objects, direction, scope, results, repetition, and relationships. An isolated neutral operation, an impression from a filename, or missing evidence for the other side cannot determine the label.
Check semantic_parameter_summary for objects, attributes, and supporting calls. Require side-event corroboration by observed actions. sandbox_unattributed cannot establish attribution on its own. Failed calls establish only attempts. State the limits imposed by filtering, truncation, errors, and unobserved follow-up behavior.
knowledge_exposed flags anchoring risk. Treat candidates as hypotheses and do not guess knowledge identifiers. Retain independently supported API, argument, and relationship facts.
Return a readable goal and the best binary_label supported by the current evidence. Prefer a binary choice even at low confidence. Use uncertain only if there is almost no evidence, the evidence conflicts, or neither side has a coherent explanation.
Return JSON only. Limit the goal to 100 characters and the rationale to 80. Limit evidence_chain and uncertainty to four items each, with at most 50 characters per item. Omit the fixed goal_abstraction_level field.
{"global_behavior_goal":"...","supporting_processes":[],"confidence":"high|medium|low","binary_label":"benign|malicious|uncertain","binary_rationale":"...","evidence_chain":[],"uncertainty":[]}
```

### Counter-hypothesis

```text
Use the existing local intents, composite relations, global goal, and trace observations to construct the strongest explanation for the opposite preliminary label. Compare both sides using the same criteria for objects, direction, scope, results, repetition, relationships, and completeness.
Keep the preliminary label if the alternative fails, change it if the alternative is stronger, and use uncertain if evidence is insufficient. Use only observed behavior. Missing evidence does not refute an explanation. Failed calls establish only attempts. Truncation limits knowledge of subsequent behavior.
Check semantic_parameter_summary. Treat knowledge candidates as hypotheses. For a knowledge_exposed intent, require independent corroboration of the object and action. A candidate alone does not support a malicious label.
Return JSON only. Limit the hypothesis and rationale to 80 characters each. Use at most three items per array and 40 characters per item.
{"opposite_hypothesis":"...","supporting_evidence":[],"contradicting_evidence":[],"missing_required_evidence":[],"risk_of_overclaim":"high|medium|low","binary_label":"benign|malicious|uncertain","binary_rationale":"..."}
```

### Arbitration

```text
Resolve the forward and counter-hypothesis labels using local summaries, composite relations, and trace evidence. If the labels agree, normally accept the agreement and explain it. If they differ, compare the evidence. Local evidence can support a judgment even with no composite processes.
Use the same standards for objects, direction, scope, results, repetition, and relationships on both sides. A single neutral operation, missing evidence for the other side, and a knowledge name cannot determine the label. Check semantic_parameter_summary. Preserve independently supported API, argument, and relationship facts when knowledge was used. Failed calls establish only attempts. Truncation limits knowledge of later behavior.
Use risk_profile as an auxiliary consistency check. Interpret its indicators and limitations together with the evidence chain. If force_binary=true, choose benign or malicious. Otherwise uncertain is allowed.
Return JSON only. Explain why the counter-hypothesis was accepted or rejected. Limit final_judgment to 100 characters. Use at most three items per array and 40 characters per item.
{"final_judgment":"...","global_behavior_goal":"...","confidence":"high|medium|low","binary_label":"benign|malicious|uncertain","binary_rationale":"...","accepted_points":[],"rejected_points":[],"evidence_chain":[],"insufficient_evidence_notes":[]}
```
