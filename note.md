The prompts used to extract entities and relations from documents in GraphRAG can be found in a couple of different locations depending on whether they are the default indexing prompts or templates used for auto-prompt tuning:

Default Indexing Prompts: The primary prompt string used during the data pipeline/indexing phase is located at: 

…/graphrag/prompts/index/extract_graph.py
 This file contains GRAPH_EXTRACTION_PROMPT, which explicitly defines the steps for the LLM to identify entities (name, type, description) and extract relationships (source, target, descriptions, strength) from text documents. It also includes the CONTINUE_PROMPT and LOOP_PROMPT used for handling longer texts.

Prompt-Tuning Templates: The templates used when generating custom tailored prompts (e.g. graphrag prompt-tune) are located at: 

…/prompt_tune/template/extract_graph.py
 This file contains multiple related templates like GRAPH_EXTRACTION_PROMPT, GRAPH_EXTRACTION_JSON_PROMPT (for structured JSON output), and UNTYPED_GRAPH_EXTRACTION_PROMPT.

 ---

The code that extracts the LLM response content and saves it to Parquet files is structured across a few files. Here's a quick trace of how that happens in GraphRAG:

LLM Output Parsing: The string response from the LLM is parsed into nodes and edges (using the networkx library) in: /Users/yu/AgyProjects/graphrag/graphrag/index/operations/extract_graph/graph_extractor.py (specifically in GraphExtractor._process_results).

Graph to DataFrame Conversion: This extracted networkx graph data is aggregated from batch tasks and converted into pandas DataFrames (entities and relationships) in: /Users/yu/AgyProjects/graphrag/graphrag/index/operations/extract_graph/extract_graph.py (specifically in _merge_entities and _merge_relationships).

Workflow Parquet Saving Trigger: The pipeline workflow that triggers the storage of these entities and relationships is located in: /Users/yu/AgyProjects/graphrag/graphrag/index/workflows/extract_graph.py (inside the run_workflow method). Here it calls write_table_to_storage().

Underlying Parquet Code: Finally, the exact pandas code that physically saves the data structures to Parquet is centralized in: /Users/yu/AgyProjects/graphrag/graphrag/utils/storage.py

async def write_table_to_storage(
    table: pd.DataFrame, name: str, storage: PipelineStorage
) -> None:
    """Write a table to storage."""
    await storage.set(f"{name}.parquet", table.to_parquet())
