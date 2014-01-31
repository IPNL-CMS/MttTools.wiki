# Presentation

These tools correspond to the Mtt analysis itself. Here, we select the events of interest ; we search for the best fit for the PDF of the signal ; we fit the background distribution. This is done for the nominal datasets and the datasets used for the systematics.

# Step1: PreSkim

  ## Presentation

At this step, we do a preselection on the events, that is:
  * we only keep events that passed our selections in Extractor ;
  * we impose a cut on the pt lepton: pt(lepton) > pt(cut)
  * we ask for at least one iteration for the MVA or Chi2 algorithm (used to find the best combination of the jets to reconstruct mtt).

The script takes as inputs the list of the Extractuples (`.list` file) and returns a `.root` output file.

  ## How to use it

```bash
MttToold> cd PreSkim
```

You have to put the list of the Extractuples you want to run on in the configuration files: `skimMC.py` for MC and `skimData.py` for data.

```bash
PreSkim> make
PreSkim> ./skimMC.py
PreSkim> ./skimData.py
```