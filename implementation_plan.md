# Goal Description
Update the graph extraction prompts and pipeline logic to extract a `relationship_type` label from the text and persist it as a column in the parquet output. This `type` attribute will be attached to each relationship, similar to how entities have a `type` attribute.

## Proposed Changes

### Prompts
#### [MODIFY] [extract_graph.py](file:///Users/yu/AgyProjects/graphrag/graphrag/prompts/index/extract_graph.py) (prompts/index)
- Update `GRAPH_EXTRACTION_PROMPT` to add `relationship_type` as a required field for relationship output (both in the instruction steps and the example outputs). The new format will be `...{tuple_delimiter}<relationship_type>{tuple_delimiter}<relationship_strength>`.
- `relationship_type` description: `one or two words that roughly categorize the relationship type, e.g. OWNERSHIP, TRADING, etc`

#### [MODIFY] [extract_graph.py](file:///Users/yu/AgyProjects/graphrag/graphrag/prompts/index/extract_graph.py) (prompt_tune/template)
- Update `GRAPH_EXTRACTION_PROMPT` (the template equivalent)
- Update `GRAPH_EXTRACTION_JSON_PROMPT` to include `"type": <relationship_type>`
- Update `UNTYPED_GRAPH_EXTRACTION_PROMPT`

### Graph Parser
#### [MODIFY] [graph_extractor.py](file:///Users/yu/AgyProjects/graphrag/graphrag/index/operations/extract_graph/graph_extractor.py) (index/operations/extract_graph)
- Update the parser logic inside [_process_results](file:///Users/yu/AgyProjects/graphrag/graphrag/index/operations/extract_graph/graph_extractor.py#179-291) to read the new `record_attributes` column representing `relationship_type` (which will be at index 4, shifting `strength` to index 5).
- If an edge already exists, append the new `type` string to the edge's existing `type` attribute if it is a new unique type (or just string concatenate it), kind of like how [source_id](file:///Users/yu/AgyProjects/graphrag/graphrag/index/operations/extract_graph/graph_extractor.py#298-301) is updated. 

### Pipeline Data Merging
#### [MODIFY] [extract_graph.py](file:///Users/yu/AgyProjects/graphrag/graphrag/prompts/index/extract_graph.py) (index/operations/extract_graph)
- Update [_merge_relationships](file:///Users/yu/AgyProjects/graphrag/graphrag/index/operations/extract_graph/extract_graph.py#113-124) to preserve the `type` column. We can aggregate by mapping `type=("type", lambda x: ", ".join(set(x)))` in the `.agg` or similar, to ensure the aggregated dataframe groups properly and preserves the relation types.

## Verification Plan
### Automated Tests
- N/A
### Manual Verification
- Will call [/Users/yu/AgyProjects/graphrag/graphrag/prompt_tune/generator/extract_graph_prompt.py](file:///Users/yu/AgyProjects/graphrag/graphrag/prompt_tune/generator/extract_graph_prompt.py) to ensure it formats properly
- Do a simple unit test script internally or inspect `pandas` operations correctness
