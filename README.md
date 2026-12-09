# MPD: Mutual Predictability Decomposition

This repository is the official project repository for our **NeurIPS 2026** paper:

**Mutual Predictability Decomposition: Learning Interpretable Cross-Set Structure via Bi-Directional Prediction**

In healthcare, patients often undergo multiple assessments that measure different aspects of their health, such as cognitive abilities and daily functioning. Although these assessments may contain related information, understanding their relationships remains challenging. An important question is whether results from one assessment can be predicted using another, and which measurements make such predictions possible.

We introduce Mutual Predictability Decomposition (MPD), a new machine learning method that identifies three types of measurements: those that can be predicted from another assessment, those that cannot themselves be predicted but help predict other measurements, and those that do not contribute to predictions between assessments. By working directly with the original measurements, MPD makes these relationships easier to understand and reveals how different assessments complement each other.

We evaluate MPD using simulated data and real-world Alzheimer's disease assessment data. The results show that MPD uncovers meaningful relationships and improves prediction accuracy compared with existing methods. With further clinical validation, MPD could help improve the design of medical assessments, reduce the time and cost of conducting multiple assessments by estimating some results from others, and provide new ways to interpret findings from one assessment through their relationships with another.

**Project materials:** [Paper (openreview)](https://openreview.net/forum?id=wA8X8awGkg) · [Poster (PDF)](presentation/poster.pdf)

## News

- **[Sep 2026]** 🎉 Our work has been accepted to **NeurIPS 2026**!

## Paper & Citation

**Zixi Qin, Yuanhao Zhuo, Wanqing Li, and Guoxin Su.**  
*Mutual Predictability Decomposition: Learning Interpretable Cross-Set Structure via Bi-Directional Prediction.*  
**NeurIPS 2026** (Accepted).

The camera-ready paper and official publication details will be linked here when available.

If you find MPD useful in your research, please cite our paper. The following BibTeX entry is **provisional** openreview version and will be updated with the final proceedings:

```bibtex
@inproceedings{qin2026mpd,
  title={Mutual Predictability Decomposition: Learning Interpretable Cross-Set Structure via Bi-Directional Prediction},
  author={Zixi Qin and Yuanhao Zhuo and Wanqing Li and Guoxin Su},
  booktitle={The Fortieth Annual Conference on Neural Information Processing Systems},
  year={2026},
  url={https://openreview.net/forum?id=wA8X8awGkg}
}
```

## Important note on data

This repository does **not** redistribute any subject-level clinical data, ADNI data, derived ADNI features, or other dataset files used in the paper.

Experiments involving the Alzheimer's Disease Neuroimaging Initiative (ADNI) require users to obtain access through the official ADNI/LONI data access process. ADNI data access is managed through the Image & Data Archive (IDA) at LONI, and users must review and agree to the ADNI Data Use Agreement before accessing the data.

Relevant official links:

- ADNI data access page: https://adni.loni.usc.edu/data-samples/adni-data/
- ADNI Data Use Agreement / access application: https://ida.loni.usc.edu/collaboration/access/appApply.jsp?project=ADNI
- ADNI documentation: https://adni.loni.usc.edu/help-faqs/adni-documentation/
- ADNI acknowledgement list: http://adni.loni.usc.edu/wp-content/uploads/how_to_apply/ADNI_Acknowledgement_List.pdf

Researchers who wish to reproduce ADNI-based experiments should apply for ADNI access independently, comply with the ADNI Data Use Agreement, and run the provided code only on data that they are authorized to access locally.

When using ADNI data in a manuscript, users should also follow the official ADNI manuscript citation and acknowledgement requirements. In particular, ADNI requests that manuscripts using ADNI data include appropriate ADNI attribution language and refer to the complete ADNI investigator list.

## Repository Status

TBD.

## Installation & Usage

TBD.

## Repository Structure

TBD.

## Release Roadmap

- [x] Create the public project repository.
- [x] Add the MIT license and initial README.
- [x] Add the project introduction after manuscript revision.
- [ ] Link the camera-ready paper and finalize the citation.
- [ ] Release the core MPD implementation.
- [ ] Add installation instructions and runnable usage examples.
- [ ] Release synthetic-data generation and experimental scripts, where distributable.

## Related Project

- [BFHD: Bidirectional Feature Harmonization Decomposition for Heterogeneous Clinical Assessments (IJCAI-ECAI 2026)](https://github.com/UOW-AMRL/IJCAI26-BFHD)

## Contact

For questions or updates, please contact us at [Zixi Qin](mailto:zq181@uowmail.edu.au) or [Yuanhao Zhuo](mailto:yz882@uowmail.edu.au), or [open an issue](https://github.com/UOW-AMRL/NeurIPS26-MPD/issues) in this repository.
