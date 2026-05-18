# Decision Support System for Metabolite Annotation Using LC-MS Data

# 1. General overview
The Decision Support System (DSS) for metabolite annotation utilizes Liquid-Chromatography Mass Spectrometry (LC-MS) data. It processes raw analytical signals from CSV files and applies rule-based reasoning through Drools to identify potential compounds and adducts.

# 2. Code Organization
The project follows a standard J2EE and Maven directory structure:

* **`src/main/java/lipid/`**: Contains the core domain model and stage logic.
    * Base entities: `Peak` (represents m/z, intensity, and retention time) and `Compound` (represents database targets with their logP and InChI).
    * Intermediate structures: `Feature`, `LabelledPeak`, and `LabelledAdductFeature` to hold deconvoluted and labelled data.
    * Annotation entities: `Annotation` and `ScoredAnnotation` for evaluating hypotheses.
    * `Adduct` Enum: Defines chemical modifications, including positive and negative multimers, along with their mass-to-charge differences.
* **`src/main/resources/`**: Houses the Drools rule files (`.drl`) used in stages 4 and 5 for knowledge-based reasoning.

# 3. Updates Performed (Staged Development)
The practice is divided into algorithmic processing (stages 1 to 3) and knowledge-based reasoning using Drools (stages 4 to 6):

* **Stage 1 (Deconvolution):** Groups the detected peaks into "Features" exclusively using the Retention Time (RT) with a tolerance window. It is a purely algorithmic process.
* **Stage 2 (Neutral Mass Calculation):** Evaluates adduct hypotheses based on the m/z to generate candidate neutral masses for each "Feature".
* **Stage 3 (DB Search):** Compares the candidate neutral masses with a database to retrieve putative annotations (possible compounds).
* **Stage 4 (Adduct Pattern Evaluation):** First use of Drools rules. It uses fuzzy logic to evaluate the compatibility between the observed adduct pattern and the expected one according to the compound class, assigning a `scoreAdduct`.
* **Stage 5 (Elution Order Evaluation):** Uses Drools rules to verify if the elution order (based on RT) is consistent with the expected one according to the compounds' logP value. Assigns a `scoreRT`.
* **Stage 6 (Final Scoring):** Integrates `scoreAdduct` and `scoreRT` through a weighted average to generate a `finalScore` and sort the ranking of candidates.

# 4. How to Build and Run
The project uses Maven for build automation and dependency management. To execute the pipeline:

* Compile the project: `mvn clean compile`
