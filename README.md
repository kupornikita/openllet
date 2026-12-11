# Extending MHS-Based Abduction in DLs through OWL API Integration
**Master Thesis** · Kupor Mykyta

## Key Resources
* [Master Thesis PDF](https://github.com/kupornikita/openllet/blob/integration/LaTex_Diplomova_Praca__1_.pdf)
* [Presentation PDF](https://github.com/kupornikita/openllet/blob/integration/Extending%20MHS-Based%20Abduction%20in%20DLs%20through%20OWL%20API%20Integration.pdf)
* [CATS Tool](https://github.com/Comenius-Abduction-Team/CATS-Abduction-Solver/tree/main/in)
* [Openllet DL Reasoner](https://github.com/kupornikita/openllet)

## Overview: Integrating `OWLKnowledgeExplorerReasoner` into Openllet
Abduction finds a hypothesis that, together with the knowledge base, entails an observation. While tableau Description Logic (DL) reasoners rely on completion graphs, model-based abduction (such as the MHS algorithm) requires access to logical models.

Current MHS solutions depend on accessing specific completion graph labels through OWL API components that expose internal reasoner structures, restricting abduction frameworks to only compatible reasoners. This work aims to broaden the applicability of MHS-based abduction by enabling DL reasoners that lack this functionality to expose completion graph labels—implementing the required OWL API support directly inside the reasoners alongside maintenance and functional upgrades to open-source reasoner codebases.

## Timeline

### 2026 Summer Semester
| Month | Milestones |
| :--- | :--- |
| **December** | Basic framework; introduction to DL and the tableau algorithm |
| **January** | Introduction to DL and MHS; literature study |
| **February** | Introduction to DL, MHS, and the OWL API |
| **March** | Review of DL and abduction tools |
| **April** | Implementation of the `OWLKnowledgeExplorerReasoner` interface in Openllet |
| **May** | Thesis skeleton creation and initial testing |

### 2026 Winter Semester
| Month | Milestones |
| :--- | :--- |
| **August** | Implemented reasoner testing (AAA vs. Pellet, negation vs. non-negation); fixed CATS timeout bug |
| **September** | Added switches and README updates in CATS; comparative evaluation of Pellet vs. JFact (memory and speed graphs); investigated Pellet memory issues |
| **October** | Comparative evaluation of Pellet vs. JFact (memory and speed graphs); analyzed timeout vs. depth limits; investigated memory leaks; fixed CATS logging bugs and updated logging, switches, and README |
| **November** | Added new logging mode (peak memory for specific levels); comparative evaluation of Pellet vs. JFact with graph generation and comparison; drafted state-of-the-art section |

## TODO
- [ ] Complete comparative evaluation
- [ ] Explore possible FaCT++ integration
- [ ] Finish writing the diploma thesis

<div align="center">
  <img src="https://volby.fmph.uniba.sk/static/FMFI_logo.png" alt="FMFI UK Logo" width="35%" />
</div>
