# Step 2: Extractor2Histo

## Presentation

```bash
PreSkim> cd ../Extractor2Histo
```

The aim of this step is to convert the Extractuples into histograms. At this point, you also do the full selection (implementation of the different cut variable, choice of MVA or Chi2 method...).

The script that fills this role is `Extractor2Histo.cpp`. You can feed the script directly with the Extractuples lists or with the skims you created in step 1. The python files correspond to the configuration files which have to be tuned to run on your own datasets.

## How to use it

Usually, you feed the script with the skims created at the step before. So, the first thing you have to do is to build a symbolic link pointing on your step 2 skims in the corresponding folder, as you have already done before in step 1.

```bash
Extractor2Histo> mkdir skims
Extractor2Histo> cd skims
skims> mkdir data
skims> mkdir semie
skims> mkdir semimu
skims> cd data
data> ln -s ../../../PreSkim/skims/<aDate>/data/* .
data> cd ../semie
semie> ln -s ../../../PreSkim/skims/<aDate>/semie/* .
semie> cd ../semimu
semimu> ln -s ../../../PreSkim/skims/<aDate>/semimu/* .
semimu> cd ../../
```
Now edit the python configuration files to adapt the script to your own datasets.

### For data

With extractDataFromSkim.py:

The script `extractDataFromSkim.py` is built like that: 

```json
files = [
    ["myHistoOutputFile1.root", "skims/data/mySkimOutputFile1.root", "type"],
    ["myHistoOutputFile2.root", "skims/data/mySkimOutputFile2.root", "type"]
]
```

where 
* myHistoOutputFile1.root is the name of your output rootfile. It will be stored in the plots/<aDate>/1-btag/data/ and plots/<aDate>/2-btag/data/ directories, where 1-btag and 2-btag corresponds to your selection "requiring exactly one b-tagged jet" or "requiring at least 2 b-tagged jets". The script generates automatically the directories <aDate>/, and aCategory stands for semimu or semie ;
* skims/data/mySkimOutputFile1.root the skims created in step 1 you have just linked ;
* "type" is an option to specify if your dataset is a semi-muonic or a semi-electronic channel ;

### For MC

With extractMCFromSkim.py:

The script `extractMCFromSkim.py` is built like that: 

```json
files = [
    ["myHistoOutputFile1.root", "skims/%s/mySkimOutputFile1.root"],
    ["myHistoOutputFile2.root", "skims/%s/mySkimOutputFile2.root"]
]
```

where 
* myHistoOutputFile1.root is the name of your output rootfile. It will be stored in the plots/<aDate>/1-btag/<aCategory>/ and plots/<aDate>/2-btag/<aCategory>/ directories, where 1-btag and 2-btag corresponds to your selection "requiring exactly one b-tagged jet" or "requiring at least 2 b-tagged jets". The script generates automatically the directories <aDate>/ and aCategory stands for semimu or semie ;
* skims/%s/mySkimOutputFile1.root the skims created in step 1 you have just linked. Note that here, you don't have to specify the type (semimu or semie): %s stands for it and the script replaces it by corresponding types automatically.

### Run the script

Now you are ready to run the script. Type the following commands:

```bash
Extractor2Histo> source ../setup_lyoserv_env.sh
Extractor2Histo> make
Extractor2Histo> ./extractDataFromSkim.py
Extractor2Histo> ./extractMCFromSkim.py
```