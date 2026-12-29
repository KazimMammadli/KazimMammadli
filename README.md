I build and evaluate language and document models, mostly for Azerbaijani. I am a Junior AI Engineer at the National Artificial Intelligence Center in Baku and a final-year Process Automation Engineering student at Baku Higher Oil School.

My focus is evaluation. I check test data for leakage, report confidence intervals and document the limitations in each repository.

<table>
  <tr>
    <td width="50%"><a href="https://github.com/KazimMammadli/azerbaijani-pii"><img src="https://raw.githubusercontent.com/KazimMammadli/azerbaijani-pii/main/docs/demo/azerbaijani-pii-preview.webp" alt="Personal data in Azerbaijani text being masked"></a></td>
    <td width="50%"><a href="https://github.com/KazimMammadli/docangle"><img src="https://raw.githubusercontent.com/KazimMammadli/docangle/main/docs/images/before_after.webp" alt="A tilted phone photo of a page and the same page straightened"></a></td>
  </tr>
  <tr>
    <td align="center">Masking personal data in Azerbaijani text</td>
    <td align="center">Straightening a photographed page before OCR</td>
  </tr>
</table>

## Selected work

- [**azerbaijani-pii**](https://github.com/KazimMammadli/azerbaijani-pii)<br>
  Finds and masks personal data in Azerbaijani text with a fine-tuned mDeBERTa and a rule layer. With a [live demo](https://huggingface.co/spaces/kazimammad/azerbaijani-pii).<br>
  *1.95% of 6,009 personal-data items left visible (95% CI 1.50–2.43%), F1 0.933, on 1,044 unseen texts.*

- [**docangle**](https://github.com/KazimMammadli/docangle)<br>
  Finds the rotation of scanned and photographed pages at any angle. On [PyPI](https://pypi.org/project/docangle/), with a [live demo](https://huggingface.co/spaces/kazimammad/docangle).<br>
  *OCR word F1 on turned pages rises from 33–68% to 97–99% (12 Azerbaijani pages, 3 engines).*

- [**azerbaijani-ner**](https://github.com/KazimMammadli/azerbaijani-ner)<br>
  Recognises people, organisations and places with XLM-RoBERTa and a CRF head. The data audit found that 19.1% of WikiANN test sentences are exact duplicates of training sentences.<br>
  *0.921 strict F1 (95% CI 0.902–0.939) on a leak-free Wikipedia test split.*

- [**az-llm-extractor**](https://github.com/KazimMammadli/az-llm-extractor)<br>
  Extracts entities with open LLMs: guided JSON, few-shot retrieval and a QLoRA fine-tune.<br>
  *False positives on 245 entity-free sentences: 39.2% with an early 7B prompt, 5.3% with retrieved examples and a filter, 2.9% with a fine-tuned 3B model.*

- [**labview-mcp-linux**](https://github.com/KazimMammadli/labview-mcp-linux)<br>
  MCP server that lets AI assistants build, wire and run LabVIEW programs on Linux.<br>
  *About 1,170 LabVIEW palette objects can be placed and wired by text.*

- **Banknote recognition for smart glasses** (team of five, private repository)<br>
  Recognises Azerbaijani banknotes for visually impaired people. My part: the augmentation study, the INT8 model pipeline and the ESP32-S3 firmware.<br>
  *Augmentation raised YOLO11m mAP@0.50 from 96.1% to 99.3%.*

## Conference papers

Interactive presentations at the 77th International Astronautical Congress (IAC 2026), Antalya, Türkiye:

- **K. Mammadli**, P. Gulubayli, A. Asgarov, R. Ahmadov, R. Mutalibov. [*Autonomous Mission Planning via Decentralized Reinforcement Learning for Resilient Spacecraft Operations*](https://iafastro.directory/iac/paper/id/114003/summary/). Space Operations Symposium.

- R. Ahmadov, **K. Mammadli**, P. Gulubayli, A. Asgarov, R. Mutalibov, F. Azimova. [*Synergistic Multi-modal Deep Learning Frameworks for High-Fidelity Climate Monitoring and Environmental Anomaly Detection*](https://iafastro.directory/iac/paper/id/113994/summary/). Earth Observation Symposium.

- R. Ahmadov, N. Javadzade, F. Azimova, S. Aghayev, **K. Mammadli**, P. Gulubayli, R. Mutalibov. [*Real-Time Post-Disaster Damage Assessment using On-Board Edge Computing and Synthetic Aperture Radar (SAR) Segmentation*](https://iafastro.directory/iac/paper/id/108443/summary/). Space Exploration Symposium.

## Award

First place in the Azerbaijan national round of EESTech Challenge 2025, "Electrical Circuits for Industry 4.0" (team of three), followed by the final in Trieste, Italy. [News](https://azertag.az/en/xeber/bhos_students_to_represent_azerbaijan_in_italy-3519635)

## Tools

**Models:** PyTorch, Hugging Face Transformers, TensorFlow, QLoRA, scikit-learn<br>
**Serving:** ONNX Runtime, vLLM, Ollama, FastAPI, Docker<br>
**Vision and documents:** OpenCV, OCR pre-processing<br>
**Evaluation:** leakage audits, bootstrap confidence intervals, annotation guidelines, MLflow

[LinkedIn](https://www.linkedin.com/in/kazimmammadli) · [Hugging Face](https://huggingface.co/kazimammad)
