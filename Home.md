Welcome to the persona2vec wiki!
# data

Basically, largest weakly connected component of the original network is used for task.

Name | Number of node | Number of edges
------------ | -------------| -------------
soc-epinions | 75,877|508,836
wiki-vote | 7,066|103,663
ca-HepTh | 8,638 | 24,827
ca-AstroPh | 17,903| 197,031
PPI of H.sapiens |3,852 |38,705
# speed analysis
Same test,train split and use 4 cores

Experiment | Elapsed time | ROC_AUC | 
------------ | -------------| ------|
soc-epinions on splitter | 1m 54s|0.902|
soc-epinions on persona2vec| 35m 52s|0.901 +- 0.0003|