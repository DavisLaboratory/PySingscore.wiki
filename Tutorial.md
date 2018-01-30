# Welcome to singscore wiki

## Install (Unix)

Ensure that you have git installed

Then
```
    pip install git+https://github.com/kristyhoran/singscore
```

## Install (Windows)
Create a conda environment
```
conda create -n myenv python=3.6
```
Install requirements
```
activate myenv
conda install numpy scipy statsmodels pandas matplotlib seaborn
```
Now install singscore
```
pip install git+https://github.com/kristyhoran/singscore
```
To deactivate myenv
```
deactivate myenv
```
or
```
source deactivate myenv
```
Example workflow
----------------
The example data was originally used in Foroutan et al 2017 (DOI: 10
.1158/1541-7786.MCR-16-0313).
Data used here can be downloaded from https://github.com/kristyhoran/singscore/tree/master/singscore/test

Generate a dataframe and set index to be the Gene Identifier
column, in this case 'EntrezID'
```python

    data = pandas.read_csv(open('test_data/entrez_sample.txt', 'r'), header =
    'infer', sep='\t')
    data = data.set_index(keys='EntrezID')
```

Get the signatures to be used

```python

    sigs = pandas.read_csv(open('test_sigs/tgfb_upDown.txt', 'r'), header =
    'infer', sep = '\t')
```

This signature is in both up and down direction, so subset based on the
direction of the gene-set

```python

    up = sigs[sigs['upDown'] == 'up']
    down = sigs[sigs['upDown'] == 'down']
```

and get a list of ids. Alternatively, a path to the up and/or down
signatures may be supplied. The target file should be a text file, with each
identifier on a new line and with no headings or other characters.

```python

    up = list(up['EntrezID'])
    down = list(down['EntrezID'])
```

For scoring both single direction (up-regulated) signatures as well as bi-directional signatures may be used. Only up_gene is a required argument
```python
    scored_data_single = score(up_gene=up, sample=data,
                    norm_method='theoretical', full_data=True)
    
    scored_data_both = score(up_gene=up, down_gene=down,sample=data,
                    norm_method='theoretical', full_data=True)
```

The dispersion of scores, generates a plot where each point represents a sample, with a score (x-axis) and the dispersion of the ranks which made up that score (y-axis). In order to plot dispersion of scores, if visualisation of different conditions is desired, then the a test string, control string and test label should be included. Otherwise points will be plotted in a uniform manner.
```python
    plotdispersion(scored_data_both, ctrlstring='Ctrl', teststring='TGFb',
                testlabel='TGFb',colour_1='g', colour_2='b',show=True)
```
[[/images/dispersion.png | width = 100]]

A barcode plot is used to visualise the distribution of ranks within a given sample. Both up and down gene sets may be used, but like score(), only an up gene set is required. 
```python
    ranked_data = rank(up_gene=up, down_gene=down, sample=data[['D_Ctrl_R1']],
                      norm_method='theoretical')
```
More than a single sample may be plotted, but nrows and ncols should be set to appropriate dimensions such that the number of samples will be fit ie for 10 samples nrows=2 and ncols=5 is an appropriate grid.
```python
    plotrankdist(ranks=ranked_data, colour_1='r', colour_2='b', show=True)
```
[[/images/barcode.png | width = 75]]

for significance test, the blue vertical line indicates the score for each sample whilst the red line indicates a significance threshold set at = 0.05, such that a score greater than this threshold may indicate that a sample significantly reflects a gene signature. The significance threshold can be excluded if desired by setting threshold = 0
```python

    permd = permutate(data, n_up=193, n_down=108)
    pvals = empiricalpval(permutations=permd, score=scored_data)

    nulldistribution(permutations=permd, score=scored_data, nrows=2, ncols=5,
                  threshold=0.05, show=True)
```
[[/images/nulldist.png | width = 110]]