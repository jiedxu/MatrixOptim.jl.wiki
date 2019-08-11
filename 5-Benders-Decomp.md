
# Benders Decomposition, MatrixOptim

According to wikipedia:

> Benders decomposition (or Benders' decomposition) is a technique in mathematical programming that allows the solution of very large linear programming problems that have a special block structure. This block structure often occurs in applications such as stochastic programming as the uncertainty is usually represented with scenarios. The technique is named after Jacques F. Benders.

## 1. Generic Benders Decomposition for Mixed Integer Linear Programming

![Standard MILP](https://github.com/edxu96/MatrixOptim/tree/master/images/standard_milp.png)

```Julia
Bender.milp(n_x, n_y, vec_min_y, vec_max_y, vec_c, vec_f,
  vec_b, mat_a, mat_b, epsilon, timesIterationMax)
```

## 2. L-Shaped Benders Decomposition for Stochastic Programming without Integer Variables in Second Stage

![Stochastic Programming without Integer Variables in Second Stage](https://github.com/edxu96/MatrixOptim/tree/master/images/l-shaped.png)

```Julia
Bender.lshaped(n_x, n_y, vec_min_y, vec_max_y, vec_f,
  vec_pi, mat_c, mat_h, mat3_t, mat3_w, epsilon, timesIterationMax)
```
