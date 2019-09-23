All of the data are being downloaded from open dataset [from Tristar system](https://ckan.multimediagdansk.pl/dataset/tristar). It is a dataset that allows to get current position of all the buses in Tricity.

First of all, there is a `Stop` model, which is a single stop every bus enters. The model in application only tahes some of the properties, because most of them are not used. Based on Stops there is a creation of Zones.
