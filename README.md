# MaintAssist

<p align="center">
  <img src="docs/maintassist-banner.svg" alt="MaintAssist project overview with a plant-maintenance question, safety-first answer, and source citations" width="1200">
</p>

Plant maintenance copilot for Apex Precision Components. Technicians ask questions in plain English and get cited answers.

1. What it does
MaintAssist answers technician questions from plant manuals, alarm codes, work orders, incident reports and SOPs, with citations. Safety steps are shown first for energy-isolation work. If the data does not contain the answer, it says "I don't know". Count, downtime and spare-part stock questions are answered exactly from Delta tables through SQL functions.

2. Architecture
•	Storage and governance: Unity Catalog catalog maintassist, schemas bronze, silver and gold. Raw CSV files in the Volume bronze.raw_files.
•	Bronze: 7 CSV files loaded as raw Delta tables (text columns, no inferred types).
•	Silver: typed, deduplicated and cleaned tables (work_orders, equipment_master, maintenance_manuals with Active only, alarm_codes, spare_parts).
•	Gold: rag_chunks (238 chunks with chunk_id, source_id, doc_type, asset_type, asset_id, status, text). Evaluation results in eval_run_v1, v2 and v3.
•	Retrieval: Mosaic AI Vector Search, Delta Sync index maintassist.gold.rag_chunks_index on endpoint maintassist_vs, embeddings from databricks-gte-large-en. Change data feed is on, chunk_id is the primary key.
•	Exact lookup: direct match on source IDs (alarm codes, incidents, manuals, SOPs) added to semantic results.
•	Generation: databricks-meta-llama-3-3-70b-instruct, temperature 0. System prompt sets the safety-first, citation, "I don't know" and out-of-scope rules.
•	Structured tools: Unity Catalog SQL functions wo_count, downtime_hours, part_stock and parts_below_min.
•	Router: count, downtime, stock and below-minimum questions go to SQL functions. Overheating-event questions go to the events rule. Everything else goes to the RAG chain.

3. Architecture diagram
See maintassist_architecture.svg in the submission folder.

4. Assumptions
•	"Last 12 months" means the dataset range (1 June to 30 November 2026). The current date is 10 December 2026, so the 12-month filter covers all data.
•	Duplicate work orders: the first row was kept. Content matched apart from formatting differences.
•	Preventive work orders have no alarm code or root cause. This is expected, not an error.
•	The word "overheat" maps to failure_mode values containing "overheat".
•	The 7 incident reports and 4 SOP-SAF documents are treated as part of the RAG corpus.
•	Dev questions are used only for evaluation. They are not in the prompt, the corpus or the code as hard-coded answers.
•	Escalation questions bring in SOP-MNT-002 through an intent rule. This is a routing rule and applies to any question with inform, escalate or notify wording.

5. How to run
•	1. Create the catalog and schemas (bronze, silver, gold) and the raw_files Volume in Unity Catalog.
•	2. Upload the 7 CSV files to the Volume.
•	3. Load the bronze tables with spark.read (header true, multiLine true, escape quote), then overwrite each as a Delta table.
•	4. Build the silver tables: dedupe, trim and uppercase IDs, parse both date formats, cast numbers, keep Active manuals.
•	5. Build gold.rag_chunks from manuals, alarm codes, work orders, SOPs and incidents. Set change data feed and the primary key on chunk_id.
•	6. Install databricks-vectorsearch, create the endpoint maintassist_vs, and create the Delta Sync index on rag_chunks.
•	7. Create the SQL functions wo_count, downtime_hours, part_stock and parts_below_min in maintassist.gold.
•	8. Load the RAG functions (retrieve, exact_lookup, safety_chunks, answer_final) and the router (route, sql_answer, events_answer, answer_router2).
•	9. Run answer_router2(question) to ask a question. Run the evaluation loop to save results to a Delta table.

6. Known limitations
•	Numbers and thresholds (e.g. 65 degC, 3.5 bar) can be missed by semantic search. Hybrid search or a reranker is the next step.
•	Safety section sometimes appears on non-safety questions.
•	The router uses keyword rules, so unusual phrasing may go to the wrong lane.
•	Status = Active is stored as metadata but not yet applied as a query filter.
•	Evaluation covers 15 questions. Recall at k is not formally measured.
•	Out of scope: fine-tuning, real-time streaming and production security hardening.

7. AI assistance declaration
An AI assistant (Claude, ChatGPT) was used for code writing, debugging and documentation. The author can explain every line submitted, including the router logic, exact lookup, SQL functions and evaluation code.
