A protocol for aggregating metadata‑related issues from across CIDGOH GitHub repositories (repos) in advance of weekly metadata curation meetings, during which term‑request items will be evaluated and assigned a priority level, curation status, and designated assignee. Issues are consolidated and monitored in the CIDGOH [Metadata Curation GitHub Project](https://github.com/orgs/cidgoh/projects/4/views/3).

## Repository Types

### Weekly-Pull

Repositories that require a weekly pull prior to review during the CIDGOH metadata curation meeting. Unfortunately, repos that do not have any pulled issues will not remain within the GitHub project view. _**Tip:** it is usually easier to just check the issue link below for new issues before trying to pull them into the GitHub project, especially if it's an unlisted repo._

- GENEPIO Ontology: https://github.com/GenEpiO/genepio/issues
- AMBR Package: https://github.com/cidgoh/AMBR_Contextual_data_Specification/issues
- B2B2B2 Package: https://github.com/cidgoh/B2B2B2_Contextual_Data_Specification/issues
- CanCOGeN SARS-CoV-2 Package: https://github.com/cidgoh/CanCOGeN_Contextual_Data_Specification/issues
- GRDI-AMR Package: https://github.com/cidgoh/GRDI_AMR_One_Health/issues
- HPAI Package: https://github.com/cidgoh/HPAI_Contextual_Data_Specification/issues
- MPox Package: https://github.com/cidgoh/MPox_Contextual_Data_Specification/issues
- PHA4GE Minimal Pathogen Agnostic Package: https://github.com/pha4ge/minimal-pathogen-agnostic-contextual-data-specification/issues
- PHA4GE SARS-CoV-2 Package: https://github.com/pha4ge/SARS-CoV-2-Contextual-Data-Specification/issues
- PHA4GE Wastewater Package: https://github.com/pha4ge/Wastewater_Contextual_Data_Specification/issues

### Case-by-Case Pull

Repositories where issue creators must manually pull their items into the Metadata Curation GitHub project. These are typically external or one‑off repositories from which we do not want to collect all issues (e.g., we only track the specific ENVO new‑term or change‑term requests we submit).

- External Ontologies; examples: 
  - ENVO Ontology: https://github.com/EnvironmentOntology/envo/issues
  - OBI Ontology: https://github.com/obi-ontology/obi/issues
  - ECTO Ontology: https://github.com/EnvironmentOntology/environmental-exposure-ontology/issues

## Protocol: Pull into Listed Repo

A **listed repo** is one that currently appears in the Metadata Curation GitHub project. A repo becomes listed only when it has at least one active issue pulled into the project.

### Quick Reference

1. Go to the [Backlog](https://github.com/orgs/cidgoh/projects/4/views/3) tab.
2. Navigate to group for the repository from you wish to pull.
3. Go to and select the search bar a the bottom of the group.
4. Select an issue from the recent items or manually type in the issue label.
5. Change the `Status` of any new-term or term-change requests to `Under Discussion`.

### Long-Form

1. **Go to the [Backlog](https://github.com/orgs/cidgoh/projects/4/views/3) tab.**
> <img width="600" height="75" alt="image" src="https://github.com/user-attachments/assets/7d5654b6-3855-4261-b6cc-5b798c035fc6" />

2. **Navigate to group for the repository from you wish to pull.**
> <img width="600" height="170" alt="image" src="https://github.com/user-attachments/assets/5f9cb06e-bc8f-425a-8b6f-ed8738be5643" />

3. **Go to and select the search bar a the bottom of the group.**
4. **Select an issue from the recent items or manually type in the issue label.** We normally only pull in open issues, not closed issues or PRs.
> <img width="600" height="268" alt="image" src="https://github.com/user-attachments/assets/8fc45a7d-6c2f-4a38-9305-3195aef83918" />

5. **Change the `Status` of any new-term or term-change requests to `Under Discussion`.** This will move the issue to the Discussion tab, reading it for the metadata curation meeting. 
> <img width="600" height="172" alt="image" src="https://github.com/user-attachments/assets/ca1c2636-04c2-4313-b49f-daafa929efec" />


## Protocol: Pull into Unlisted Repo

An **unlisted repository** is one that does not currently appear in the Metadata Curation GitHub project because it has no active issues pulled into the project. It remains unlisted until an issue from that repository is added.

### Quick Reference

1. Go to the [Backlog](https://github.com/orgs/cidgoh/projects/4/views/3) tab.
2. Change the view to no longer group by repositories (or any other grouping). Note: Do not save this view.
3. Go to the search bar at the bottom of the view.
4. Type `#repo-name` and select the desired repository.
5. Select an issue from the recent items or manually type in the issue label.
6. Change the `Status` of any new-term or term-change requests to `Under Discussion`.

### Long-Form

1. **Go to the [Backlog](https://github.com/orgs/cidgoh/projects/4/views/3) tab.**
> <img width="600" height="75" alt="image" src="https://github.com/user-attachments/assets/7d5654b6-3855-4261-b6cc-5b798c035fc6" />

2. **Change the view to no longer group by repositories (or any other grouping)**. Note: Do not save this view.
> <img width="400" height="418" alt="image" src="https://github.com/user-attachments/assets/f246a652-b9eb-4e3a-b065-b5ee1e459eeb" />

3. **Go to the search bar at the bottom of the view.**
> <img width="600" height="261" alt="image" src="https://github.com/user-attachments/assets/092fc9a9-2df5-4cd1-8e7c-d3327231618b" />

4. **Type `#repo-name` and select the desired repository.**
> <img width="600" height="138" alt="image" src="https://github.com/user-attachments/assets/5268ab54-01c8-4602-b03c-5a85fa280099" />

5. **Select an issue from the recent items or manually type in the issue label.** We normally only pull in open issues, not closed issues or PRs.
> <img width="500" height="332" alt="image" src="https://github.com/user-attachments/assets/cd2cab34-94af-4278-b743-00223dd89a18" />

6. **Change the `Status` of any new-term or term-change requests to `Under Discussion`.** This will move the issue to the Discussion tab, reading it for the metadata curation meeting. 
> <img width="600" height="172" alt="image" src="https://github.com/user-attachments/assets/ca1c2636-04c2-4313-b49f-daafa929efec" />


