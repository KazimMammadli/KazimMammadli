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
  Finds and masks personal data in Azerbaijani text with a fine-tuned mDeBERTa and a rule layer.<br>
  *1.95% of 6,009 personal-data items left visible (95% CI 1.50–2.43%), F1 0.933, on 1,044 unseen texts.*

- [**docangle**](https://github.com/KazimMammadli/docangle)<br>
  Finds the rotation of scanned and photographed pages at any angle. On [PyPI](https://pypi.org/project/docangle/), with a [live demo](https://huggingface.co/spaces/kazimammad/docangle).<br>
  *OCR word F1 on turned pages rises from 33–68% to 97–99% (12 Azerbaijani pages, 3 engines).*

- [**azerbaijani-ner**](https://github.com/KazimMammadli/azerbaijani-ner)<br>
  Recognises people, organisations and places with XLM-RoBERTa and a CRF head. The data audit found that 19.1% of the WikiANN test set are exact duplicates of training sentences.<br>
  *0.921 strict F1 (95% CI 0.902–0.939) on a leak-free Wikipedia test split.*

- [**az-llm-extractor**](https://github.com/KazimMammadli/az-llm-extractor)<br>
  Extracts entities with open LLMs: guided JSON, few-shot retrieval and a QLoRA fine-tune.<br>
  *False positives on 245 entity-free sentences: 39.2% with an early 7B prompt, 5.3% with retrieved examples and a filter, 2.9% with a fine-tuned 3B model.*

- [**labview-mcp-linux**](https://github.com/KazimMammadli/labview-mcp-linux)<br>
  MCP server that lets AI assistants build, wire and run LabVIEW programs on Linux.<br>
  *About 1,170 LabVIEW palette objects can be placed and wired by text.*

## Conference paper

*Autonomous Mission Planning via Decentralized Reinforcement Learning for Resilient Spacecraft Operations*, with R. Ahmadov, P. Gulubayli, A. Asgarov and R. Mutalibov. Interactive presentation, 77th International Astronautical Congress (IAC 2026), Antalya, Türkiye. [IAF record](https://iafastro.directory/iac/paper/id/114003/summary/)

## Tools

**Models:** PyTorch, Hugging Face Transformers, TensorFlow, QLoRA, scikit-learn<br>
**Serving:** ONNX Runtime, vLLM, Ollama, FastAPI, Docker<br>
**Vision and documents:** OpenCV, OCR pre-processing<br>
**Evaluation:** leakage audits, bootstrap confidence intervals, annotation guidelines, MLflow

[LinkedIn](https://www.linkedin.com/in/kazimmammadli) · [Hugging Face](https://huggingface.co/kazimammad)
