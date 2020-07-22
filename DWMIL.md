* on each data chunk ![d] at timestamp ![t], a new classifier ![H] is learned
* the new classifier ![H] is merged with ![\mathcal{H}(t-1)] to form the set ![\mathcal{H}(t)]
* classifiers are associated with the vector of weights, denoted as $w^{(t)} = [w_1^{(t)}, ... ,w_m^{(t)}]^T$
* weights measure the importance of the classifiers in the set
* a weight $w_j^{(t)}$ for classifier $H_j^{(t)}$ is reduced on each timestamp
* the adjusted weight is given by $w_j^{(t)} = (1 - \epsilon_j^{(t)}) \cdot w_j^{(t - 1)}$
* finally, new data $x$ is predicted with $sign(\sum_{j=1}^{m} w_j^{(t)} \cdot H_j^{(t)}(x))$

[d]: https://chart.apis.google.com/chart?cht=tx&chl=\mathcal{D}(t)
[t]: https://chart.apis.google.com/chart?cht=tx&chl=t
[H]: https://chart.apis.google.com/chart?cht=tx&chl=H
[\mathcal{H}(t-1)]: https://chart.apis.google.com/chart?cht=tx&chl=\mathcal{H}(t-1)
[\mathcal{H}(t)]: https://chart.apis.google.com/chart?cht=tx&chl=\mathcal{H}(t)
