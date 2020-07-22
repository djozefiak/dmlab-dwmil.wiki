* on each data chunk ![\mathcal{D}(t)] at timestamp ![t], a new classifier ![H] is learned
* the new classifier ![H] is merged with ![\mathcal{H}(t-1)] to form the set ![\mathcal{H}(t)]
* classifiers are associated with the vector of weights, denoted as ![w]
* weights measure the importance of the classifiers in the set
* a weight ![w_j] for classifier ![H_j] is reduced on each timestamp
* the adjusted weight is given by ![w_jt]
* finally, new data ![x] is predicted with ![sign]

[\mathcal{D}(t)]: https://chart.apis.google.com/chart?cht=tx&chl=\mathcal{D}(t)
[t]: https://chart.apis.google.com/chart?cht=tx&chl=t
[H]: https://chart.apis.google.com/chart?cht=tx&chl=H
[\mathcal{H}(t-1)]: https://chart.apis.google.com/chart?cht=tx&chl=\mathcal{H}(t-1)
[\mathcal{H}(t)]: https://chart.apis.google.com/chart?cht=tx&chl=\mathcal{H}(t)
[w]: https://chart.apis.google.com/chart?cht=tx&chl=$w^{(t)}=[w_1^{(t)},...,w_m^{(t)}]^T$
[w_j]: https://chart.apis.google.com/chart?cht=tx&chl=w_j^{(t)}
[H_j]: https://chart.apis.google.com/chart?cht=tx&chl=H_j^{(t)}
[w_jt]: https://chart.apis.google.com/chart?cht=tx&chl=w_j^{(t)}=(1-\epsilon_j^{(t)})\cdot{}w_j^{(t-1)}
[x]: https://chart.apis.google.com/chart?cht=tx&chl=x
[sign]: https://chart.apis.google.com/chart?cht=tx&chl=sign(\sum_{j=1}^{m}w_j^{(t)}\cdot{}H_j^{(t)}(x))