```python
import numpy as np, sys, time
from scipy.optimize import minimize

N = 50
IU = np.triu_indices(N, 1)
M = len(IU[0])

def unpack(x):
    return x[:3 * N].reshape(N, 3), x[3 * N]

def project(P):
    return P / np.linalg.norm(P, axis=1, keepdims=True)

def cons_norm(x):
    P, _ = unpack(x)
    return 1 - np.sum(P * P, axis=1)

def cons_norm_jac(x):
    P, _ = unpack(x)
    J = np.zeros((N, 3 * N + 1))
    for i in range(N):
        J[i, 3 * i:3 * i + 3] = -2 * P[i]
    return J

def cons_dist(x):
    P, t = unpack(x)
    d2 = np.sum((P[IU[0]] - P[IU[1]]) ** 2, axis=1)
    return d2 - t * t

def cons_dist_jac(x):
    P, t = unpack(x)
    diff = P[IU[0]] - P[IU[1]]
    J = np.zeros((M, 3 * N + 1))
    rows = np.arange(M)
    for k in range(3):
        J[rows, 3 * IU[0] + k] = 2 * diff[:, k]
        J[rows, 3 * IU[1] + k] = -2 * diff[:, k]
    J[:, -1] = -2 * t
    return J

cons = [
    {'type': 'eq', 'fun': cons_norm, 'jac': cons_norm_jac},
    {'type': 'ineq', 'fun': cons_dist, 'jac': cons_dist_jac},
]

def obj(x):
    return -x[3 * N]

def obj_jac(x):
    g = np.zeros(3 * N + 1)
    g[3 * N] = -1
    return g

def mind(P):
    d2 = np.sum((P[:, None, :] - P[None, :, :]) ** 2, axis=2)
    return np.sqrt(d2[IU].min())

def solve(P0, t0=None, maxiter=800):
    if t0 is None:
        d2 = np.sum((P0[:, None, :] - P[None, :, :]) ** 2, axis=2)
        t0 = np.sqrt(d2[IU].min())
    x0 = np.concatenate([P0.ravel(), [t0]])
    res = minimize(obj, x0, jac=obj_jac, constraints=cons, method='SLSQP',
                   options={'maxiter': maxiter, 'ftol': 1e-12})
    P, t = unpack(res.x)
    P = project(P)
    return mind(P), P, res.status

def fib_start(twist):
    i = np.arange(N) + 0.5
    z = 1 - 2 * i / N
    phi = np.arccos(z)
    gold = np.pi * (1 + 5 ** 0.5)
    theta = gold * i + twist
    return np.stack([np.cos(theta) * np.sin(phi), np.sin(theta) * np.sin(phi), z], axis=1)

if __name__ == '__main__':
    seed = int(sys.argv[1])
    rng = np.random.default_rng(seed)
    best = (-1, None)
    for it in range(30):
        if it == 0 and seed % 2 == 0:
            P0 = fib_start(rng.uniform(0, 2 * np.pi))
        else:
            P0 = project(rng.normal(size=(N, 3)))
        m, P, st = solve(P0)
        for k in range(4):
            m2, P2, st2 = solve(project(P + 0.04 * rng.normal(size=P.shape)))
            if m2 > m:
                m, P = m2, P2
        if m > best[0]:
            best = (m, P)
        print(seed, it, m, 'status', st, flush=True)
    np.savez(f'sq_{seed}.npz', P=best[1], md=best[0])
    print('BEST', seed, best[0])
```

Direct max-min search: SLSQP maximizing t subject to all pairwise squared distances ≥ t² and unit norms, with analytic Jacobians; 30 starts per worker plus 4 kick-rounds each (basin hopping). Run with `OMP_NUM_THREADS=1` on 8 parallel workers (BLAS oversubscription otherwise stalls it ~10x).
