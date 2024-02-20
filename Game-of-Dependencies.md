

## Stages

### 1 - **Back to Basics**

$$
\begin{aligned}
y &\sim p(y|\theta)
\end{aligned}
$$

- Model: Empirical Distribution, e.g. Histogram, KDE, Regression
- Inference: Ad-Hoc, MLE
- Uncertainty: Bootstrapping, i.e. resampling with replacement

***

### 2 - **Modernization**

> Now, we will use a modern PPL to define our model

$$
\begin{aligned}
y &\sim p(y|\theta)p(\theta)
\end{aligned}
$$

- Model: GEVD, GPD, PP
- Inference: MLE, MAP, VI, MF, MCMC, 

***

### 3 - **Latent Variables**

> We will add some

$$
\begin{aligned}
y &\sim p(y|z)p(z|\theta)p(\theta)
\end{aligned}
$$

***

### 4 - Add Covariates

> Here, we add some variables which we believe are dependent

$$
\begin{aligned}
y &\sim p(y|z)p(z|x,\theta)p(\theta)
\end{aligned}
$$

- Covariates: 

***

### 5 - Spatial Field

$$
\begin{aligned}
y &\sim p(y|z)p(z|x,f,\theta)p(f|\alpha)p(\theta)p(\alpha)
\end{aligned}
$$

***

### 6 - Dynamical Model

$$
\begin{aligned}
\text{Emission Model}: && && y_t &\sim p(y_t|z_t) \\
\text{Transmission Model}: && && z_t &\sim p(z_t|z_{t-1}) \\
\text{Initial State}: && && z_0 &\sim p(z_0)
\end{aligned}
$$