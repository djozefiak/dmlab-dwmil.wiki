* on each data chunk ![\mathcal{D}(t)] at timestamp ![t], a new classifier ![H] is learned
* the new classifier ![H] is merged with ![Ht1] to form the set ![Ht]
* classifiers are associated with the vector of weights, denoted as ![w]
* weights measure the importance of the classifiers in the set
* a weight ![wj] for classifier ![Hj] is reduced on each timestamp
* the adjusted weight is given by ![wjt]
* finally, new data ![x] is predicted with ![sign]

[\mathcal{D}(t)]: https://chart.apis.google.com/chart?cht=tx&chl=\mathcal{D}(t)
[t]: https://chart.apis.google.com/chart?cht=tx&chl=t
[H]: https://chart.apis.google.com/chart?cht=tx&chl=H
[Ht1]: https://chart.apis.google.com/chart?cht=tx&chl=\mathcal{H}(t-1)
[Ht]: https://chart.apis.google.com/chart?cht=tx&chl=\mathcal{H}(t)
[w]: https://chart.apis.google.com/chart?cht=tx&chl=$w^{(t)}=[w_1^{(t)},{}...,w_m^{(t)}]^T$
[wj]: https://chart.apis.google.com/chart?cht=tx&chl=w_j^{(t)}
[Hj]: https://chart.apis.google.com/chart?cht=tx&chl=H_j^{(t)}
[wjt]: https://chart.apis.google.com/chart?cht=tx&chl=w_j^{(t)}=(1-\epsilon_j^{(t)})\cdot{}w_j^{(t-1)}
[x]: https://chart.apis.google.com/chart?cht=tx&chl=x
[sign]: https://chart.apis.google.com/chart?cht=tx&chl=sign(\sum_{j=1}^{m}w_j^{(t)}\cdot{}H_j^{(t)}(x))