# Extralit

### Join us to contribute to Extralit's development this summer!

Here are the projects available for GSoC contributors:

- Project #1: [Enhance PDF Table Extraction Pipeline](#project-idea-1-enhance-pdf-table-extraction-pipeline) [**Core Development** | **Computer Vision** | **High Complexity** | **350 hours**]
- Project #2: [Data Integration Pipeline for Collaborative Data Extraction](#project-idea-2-data-integration-pipeline-for-collaborative-data-extraction) [**Core Development** | **Data Engineering** | **High Complexity** | **350 hours**]
- Project #3: [Interactive Schema Editor UI](#project-idea-3-interactive-schema-editor-ui) [**Frontend** | **UI/UX** | **Medium Complexity** | **175 hours**]
- Project #4: [Optimized LLM Extraction with Specialized Models](#project-idea-4-optimized-llm-extraction-with-specialized-models) [**Exploratory** | **NLP/LLMs** | **Medium Complexity** | **350 hours**]
- Project #5: [Cloud Infrastructure and Model Serving Pipeline](#project-idea-5-cloud-infrastructure-and-model-serving-pipeline) [**Infrastructure** | **DevOps** | **Medium Complexity** | **175 hours**]
### License

MIT: https://github.com/extralit/extralit/blob/main/LICENSE

### Code of Conduct

https://github.com/extralit/.github/blob/main/CODE_OF_CONDUCT.md


## Project Idea 1: Enhance PDF Table Extraction Pipeline

### Abstract

Scientific literature often contains critical data in complex tables and figures that are difficult to extract accurately. This project aims to enhance Extralit's PDF table extraction pipeline by implementing improved algorithms for table detection, structure recognition, and content extraction from scientific papers. The goal is to deploy a new PDF processing server with increased speed and extraction accuracy for complex table formats commonly found in research papers.

### Current State

Extralit currently has table extraction capabilities using a number of Vision Transformers ML models, but cannot reach 100% accuracy in extracting complex table formats, which often required additional human annotation. The extraction pipeline also needs improvements to quickly process hundreds of research papers at cheaper costs.

### Tasks

- Explore Vision-Language Models (VLMs) and traditional machine learning (ML) approaches for structured table extraction.
- Implement a table extraction algorithm utilizing a combination of models to better identify and extract tables in PDFs
- Parse outputs from the extraction algorithm to handle varied document layouts, complex tables, and detect table headers
- Create a post-processing pipeline to clean and normalize extracted table data
- Integrate with Extralit's schema-driven extraction data pipeline and PDF annotation UI
- Run evaluation metrics to measure latency, costs and accuracy against human-annotated gold standards
- Stretch goal: Explore techniques to extract data from data visualizations in figures

### Expected Outcomes

- Improved table extraction component with higher accuracy on complex scientific tables
- Enhanced ability to maintain relationships between table elements (headers, rows, cells)
- Integration with Extralit's workflow orchestration system ([Project Idea #2](#project-idea-2-data-integration-pipeline-for-collaborative-data-extraction))
- Documentation and examples demonstrating the improved capabilities
- Test suite with evaluation metrics for assessing extraction quality

### Details

- Prerequisites:
  - Python programming experience
  - Experience with image processing or computer vision libraries (OpenCV, pdf2image)
  - Familiarity with PDF parsing libraries (Marker, PyMuPDF, PDFMiner)
  - Understanding of document structure analysis
  - Basic knowledge of machine learning (optional but helpful)
- Duration: 350 hours
- Complexity: High
- Project Type: Core development
- Potential Mentor(s): Jonny Tran

### References

- [Marker Documentation](https://github.com/VikParuchuri/marker)
- [PyMuPDF Documentation](https://pymupdf.readthedocs.io/)
- [Table-Transformer Research](https://openaccess.thecvf.com/content/CVPR2022/html/Smock_PubTables-1M_Towards_Comprehensive_Table_Extraction_From_Unstructured_Documents_CVPR_2022_paper.html)



## Project Idea 2: Data Integration Pipeline for Collaborative Data Extraction

### Abstract
Develop a unified data workflow system that orchestrates the entire extraction process from PDF ingestion to final structured dataset creation. This project involves building both the backend orchestration layer and a web-based dashboard that allows researchers to monitor extraction progress, track annotation history, and validate extracted data across multiple documents. The system will automatically update final datasets when annotations change, ensuring data consistency throughout the extraction lifecycle.

### Current State

Extralit currently manages extraction through individual annotation records, but lacks a centralized system to coordinate the entire workflow. Users must rely on Python code to initialize records and track progress, with no easy way to monitor extraction status across multiple documents or automatically update datasets when schemas change or new papers are added.

### Tasks
- Design a flexible data orchestration architecture that integrates with Extralit's existing components
- Implement an ETL pipeline that consolidates annotations into structured, analysis-ready datasets
- Develop a dynamic dashboard UI that displays extraction progress, pending tasks, and validation status
- Create mechanisms for automatic record generation when schemas or document sets change
- Implement data lineage tracking to link extracted data points back to source annotations
- Build dataset versioning capabilities to track changes over time


### Expected Outcomes
- A complete data workflow orchestration system integrated with Extralit's backend
- Web-based dashboard providing real-time extraction progress visualization
- Automated dataset generation and updating based on annotation changes
- Clear data provenance tracking linking dataset values to specific annotations
- Documentation and tutorials for using the orchestration system


### Details

- Prerequisites:
  - Experience with data pipeline design and ETL processes
  - Familiarity with workflow orchestration tools (Airflow, Flyte, Metaflow, etc.)
  - Knowledge of web application development (Vue.js preferred)
  - Skills in data modeling and database design
  - Understanding of RESTful API design
- Duration: 350 hours
- Complexity: High
- Project Type: Core development
- Potential Mentor(s): Jonny Tran

### References

- [Argilla Record Annotation Documentation](https://docs.argilla.io/latest/how_to_guides/distribution/)
- [Extralit Documentation](https://docs.extralit.ai)
- [Metaflow Documentation](https://metaflow.org)



## Project Idea 3: Interactive Schema Editor UI

### Abstract

Design and implement an intuitive, visual schema editor that allows researchers to define extraction schemas without writing code. The editor will provide a drag-and-drop interface for creating data fields, relationships, and validation rules, making it easier to change the data extraction requirements. This project will significantly lower the barrier to adoption for domain experts who need to extract structured data from scientific literature.

### Current State

Currently, Extralit schemas must be defined programmatically using Python or the CLI, which limits accessibility for non-technical users. The current approach also makes it difficult for users to leverage all of Extralit's extraction capabilities without deep technical knowledge of the system.

### Tasks

- Research and document common extraction schema patterns across 3-5 scientific domains
- Collaborate on designing and developing a user-friendly schema creation UI, guided by insights from UX research
- Implement a front-end interface using Vue.js/TypeScript or other web component frameworks
- Create interactive components for defining entities, attributes, and relationships definition
- Develop real-time validation and preview capabilities
- Implement schema versioning and sharing features
- Integrate with Extralit's backend APIs
- Stretch goal: Add LLM-powered suggestions to auto-complete schema fields based on context

### Expected Outcomes

- A fully functional visual schema editor integrated with Extralit web UI
- Support for all schema features available in the programmatic API
- User documentation and tutorials for the schema editor
- Usability testing results and improvements based on feedback
- Comprehensive test suite ensuring reliability and correctness

### Details

- Prerequisites:
  - Experience with Vue.js and/or React for building interactive web applications
  - Knowledge of UI/UX design process
  - Familiarity with data modeling and scientific review databases
- Duration: 175 hours
- Complexity: Medium
- Potential Mentor(s): Jonny Tran, Dianne Ting

### References

- DrawDB: https://github.com/drawdb-io/drawdb
- Extralit Documentation: https://docs.extralit.ai
- Vue.js Documentation: https://vuejs.org/
- Pandera Documentation: https://pandera.readthedocs.io/en/stable/dataframe_models.html
- Figma (for UI design): https://www.figma.com/




## Project Idea 4: Optimized LLM Extraction with Specialized Models

### Abstract
Enhance Extralit's document extraction accuracy and efficiency by implementing a hybrid approach that combines large language models (LLMs) with specialized smaller models for domain-specific tasks. This project will focus on optimizing prompt engineering, improving retrieval-augmented generation (RAG) techniques, and incorporating specialized NLP models for entity recognition in scientific literature. The goal is to achieve higher extraction accuracy and reliability from unstructured and structured data on a variety of document types.

### Current State
Extralit currently relies on LLM structured outputs for data extraction using LlamaIndex, which may not always have full recall on domain-specific data, and can be computationally expensive. There's an opportunity to improve extraction accuracy and efficiency by optimizing prompt engineering or incorporating specialized models for specific tasks within the extraction pipeline.

### Tasks
- Implement RAG/agentic approaches to improve context-aware schema-constrained extraction from long documents
- Evaluate and optimize prompt engineering techniques for data extraction from unstructured text and table data
- Experiment with Python libraries for LLM structured outputs
- Evaluate pipeline on expert-annotated data using existing evaluation infrastructure (Langfuse) to measure accuracy, latency, and cost metrics
- Implement structured output validation to ensure extraction consistency


### Expected Outcomes
- Improved extraction accuracy over full-context LLM approaches
- Reduced computational costs through selective use of smaller specialized models
- A flexible pipeline that can incorporate both general and specialized models
- Comprehensive evaluation framework with performance metrics
- Integration with Extralit's workflow orchestration system ([Project Idea #2](#project-idea-2-data-integration-pipeline-for-collaborative-data-extraction))
- Reports of optimization techniques and benchmarking results


### Details

- Prerequisites:
  - Knowledge of with NLP and language model implementation
  - Experience with prompt engineering and RAG techniques implementations
  - Skills in model evaluation and performance optimization
  - Familiarity with scientific literature
  - Experience with structured output parsing and validation
- Duration: 350 hours
- Complexity: Medium
- Project Type: Risky/Exploratory
- Potential Mentor(s): Jonny Tran

### References
- [BAML](https://github.com/BoundaryML/baml)
- [Vector store search](https://docs.llamaindex.ai/en/stable/examples/vector_stores/ElasticsearchIndexDemo/)

## Project Idea 5: Cloud Infrastructure and Model Serving Pipeline

### Abstract
Build a robust, scalable infrastructure for deploying Extralit's ML models and services across multiple environments, from development to production. This project will enhance existing CI/CD pipelines, extend Kubernetes orchestration on Google Cloud Platform (GCP), and create democratized deployment options through Hugging Face Spaces. The focus will be on implementing comprehensive monitoring and observability solutions while optimizing model serving performance across diverse deployment scenarios.

### Current State
Extralit uses GitHub Codespaces for development environment setup with Kubernetes and has implemented GitHub Actions for CI/CD. While infrastructure-as-code templates exist for reproducible environments, the project lacks dedicated centralized deployment monitoring and observability tools. There is a way for community users to use a lightweight version of Extralit on platforms like Hugging Face Spaces, but the current model serving infrastructure doesn't scale efficiently or is highly available.

### Tasks
- Implement comprehensive monitoring and observability solutions for ML model performance and infrastructure health
- Extend existing Kubernetes configurations to optimize for different workload types (batch processing, real-time inference) and compute backends (CPU, GPU, TPU)
- Create simplified deployment configurations for Hugging Face Spaces to enable community access
- Develop performance optimization strategies for model serving in both cloud and resource-constrained environments
- Design dashboards that provide insights into system performance, model metrics, and resource utilization
- Automate scaling policies based on workload patterns and resource efficiency

### Expected Outcomes
- Comprehensive monitoring and observability stack integrated with Kubernetes deployments
- Performance-optimized Kubernetes configurations for different workload types
- Streamlined deployment process for Hugging Face Spaces with minimal resource requirements
- Centralized logging and alerting system with actionable notifications
- Interactive dashboards for visualizing system performance and model metrics
- Documentation covering monitoring, scaling, and deployment optimizations
- Performance benchmarks comparing different deployment configurations

### Details
- Prerequisites:
  - Experience with Kubernetes and container orchestration
  - Familiarity with observability tools (Prometheus, Grafana, etc.)
  - Knowledge of Google Cloud Platform services
  - Understanding of ML model serving requirements and optimization techniques
  - Experience with monitoring infrastructure and metrics collection
  - Familiarity with logging systems and log aggregation
- Duration: 175 hours
- Complexity: Medium
- Project Type: Infrastructure/Automation
- Potential Mentor(s): Jonny Tran

### References
- [Hugging Face Spaces Documentation](https://huggingface.co/docs/hub/spaces)
- [Google Kubernetes Engine Documentation](https://cloud.google.com/kubernetes-engine/docs)
- [Prometheus Documentation](https://prometheus.io/docs/introduction/overview/)
- [Grafana Documentation](https://grafana.com/docs/)
- [OpenTelemetry for Observability](https://opentelemetry.io/docs/)
