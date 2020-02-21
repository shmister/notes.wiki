Feature selection
https://machinelearningmastery.com/feature-selection-in-python-with-scikit-learn/
https://medium.com/towards-data-science/reducing-dimensionality-from-dimensionality-reduction-techniques-f658aec24dfe
http://www.cs.colostate.edu/~draper/papers/bins_iccv01.pdf


word2vec
https://iksinc.wordpress.com/tag/continuous-bag-of-words-cbow/

GANs, ALI
https://stats.stackexchange.com/questions/187330/kl-divergence-and-expectations
https://arxiv.org/pdf/1606.05908.pdf
https://github.com/dylanthomas/tensorflow/blob/master/xavier_init.py
http://papers.nips.cc/paper/5423-generative-adversarial-nets.pdf
https://wiseodd.github.io/techblog/2016/09/17/gan-tensorflow/
http://www.stat.cmu.edu/~cshalizi/mreg/15/lectures/06/lecture-06.pdf
https://arxiv.org/pdf/1701.00160.pdf
https://github.com/oduerr/dl_tutorial/tree/master/tensorflow/vae
https://arxiv.org/pdf/1602.04938.pdf
https://arxiv.org/pdf/1402.1128v1.pdf
https://github.com/tensorflow/tensorflow/blob/master/tensorflow/examples/udacity/6_lstm.ipynb


import numpy as np
from scipy.optimize import minimize

print("Start")

a = np.array([1.2, 2.3, 4.2, 5.4, 20])
b = np.array([1, 5, 6, 8, 10])
c = np.array([5.4, 6.2, 1.9, 2, 15])

m = np.vstack([a,b,c])
y = np.array([44,	65.6,	57,	71.2,	270])


def loss(x):
    return np.sum(np.square((np.dot(x, m) - y)))

cons = ({'type': 'eq',
         'fun' : lambda x: np.sum(x) - 1.0})


x0 = np.zeros(m.shape[0])
res = minimize(loss, x0,
               method='SLSQP',
               constraints=cons,
               bounds=[(-2, 2) for i in range(m.shape[0])],
               options={'disp': True},
               tol = 1E-7)

print(res.x)