#Step1: PreSkim

## Presentation

```bash
MttTools> cd PreSkim
```

At this step, we do a preselection on the events, that is:
  * we only keep events that passed our selections in Extractor (`isSel == 1`);
  * we impose a cut on the pt lepton: pt(lepton) > ptLeptonCut (`ptLeptonCut = 26 GeV` if the lepton is a muon and `ptLeptonCut = 30 GeV` if the lepton is an electron) ;
  * The TOP reference selection excludes electron with SuperCluster eta between 1.4442 and 1.5660. The TopTrigger efficiency does the same thing, but using electron eta instead of SuperCluster eta. That's why, in the step, we redo a cut on electron eta (we require `fabs(etaLepton) < 1.442 && fabs(etaLepton) >= 1.5660`) ;
  * we ask for at least one iteration for the MVA or Chi2 algorithm (used to find the best combination of the jets to reconstruct mtt).

The script containing this preselection and all the histogramms at generator level is `preSkim.cpp`. It is the script you have to edit if you want to change the preselection or add a generator-level histogram. The python files correspond to the configuration files which have to be tuned to run on your own datasets.

## How to use it

The script `preSkim.cpp` takes as inputs the list of the Extractuples (`.list` file) and returns a `.root` output file. You have to put the list of the Extractuples you want to run on in the configuration files: `skimMC.py` for MC and `skimData.py` for data.

You can make a symbolic link of the Extractuples lists you have generated after the Extractor step (see the instructions [here](https://github.com/IPNL-CMS/MttExtractorAnalysis/wiki/Usage)). If we consider that the the folder containing the lists of your Extractuples, as given in the example, is `/<path>/MyListsFolder1`, you can create a symbolic link just by typing these few commands:

```bash
PreSkim> mkdir lists
PreSkim> cd lists
lists> ln -s /<path>/MyListsFolder1/*.list .
lists> cd ../
```
Now, edit the `skimMC.py` and `skimData.py` scripts and complete them with the correct informations as explained below.

### For data

The script is built like that: 

```json
files = [
    ["mySkimOutputFile1.root", "lists/myDataset1.list", "type"],
    ["mySkimOutputFile2.root", "lists/myDataset2.list", "type"]
]
```
where 
* myOutputFile1.root is the name of your output rootfile, called a skim. It will be stored in the skims/<aDate>/<aCategory> directory (the script generates automatically the directories "<aDate>" and "<aCategory>" where aDate is the date when you create your directory and aCategory can be data, semimu or semie) ;
* lists/myDataset1.list the lists of the Extractuples you have just linked ;
* "type" is an option to specify if your dataset is a semi-muonic or a semi-electronic channel ;

Just adapt the script to run on your own datasets.


### For MC

The script is built like that: 

```json
files = [
    ["mySkimOutputFile1.root", "lists/myDataset1_%s.list"],
    ["mySkimOutputFile2.root", "lists/myDataset2_%s.list"]
]
```
where 
* myOutputFile1.root is the name of your output rootfile, called a skim. It will be stored in the skims/<aDate>/<aCategory> directory (the script generates automatically the directories "<aDate>" and "<aCategory>" where aDate is the date when you create your directory and aCategory can be data, semimu or semie) ;
* lists/myDataset1.list the lists of the Extractuples you have just linked. Note that here, you don't have to specify the type (semimu or semie): %s stands for it (don't forget to remove "semie" or "semimu" from your lists name and replace it by "%s") and the script replaces it by corresponding types.

Just adapt the script to run on your own datasets.


### Run the script

Now you are ready to run the script. Type the following commands:

```bash
PreSkim> source ../setup_lyoserv_env.sh
PreSkim> grid-proxy-init
PreSkim> make
PreSkim> ./skimMC.py
PreSkim> ./skimData.py
```