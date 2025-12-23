# MC Smulation

The purpose of Monte Carlo is to simulate a real life experiment that depends on randomness to some extent.

* Counting number of radioactive decays from some radioactive source in a time interval $\Delta t$. The random variable here number of counts $N$ (positive integer) and follows a **Poisson** probability mass function.

$$f(x) = \frac{e^{-\lambda} \lambda^x}{x!}$$

* Determining the energy of detected particles in a detector cell in the ATLAS calorimeter in a time interval $\Delta t$. The random variable here is energy $E$ (positive real number) and the corresponding probability density function is.

$$f(x) = F_1e^{-\sqrt{x/E_1}} + F_2e^{-\sqrt{x/E_2}}$$

* Determining the distance a particle travels through matter before it completely decays. The random variable here is distance $X$ and a really simple probability density function model might be

$$f(x) = \frac{x_0}{x^2} \hspace{10mm} x \geq x_0$$

* **Estimating a value for $\pi$**

For most cases this boils down into two steps

#### 1: Generate Random Variables According to a Distribution
#### 2: Use These Random Variables to Conduct Some Experiment

## 1: Generate Random Variables According to a Distribution

### 1.1 Inverting the CDF Analytically

**Theorem**: If a random variable $X$ has a CDF of $F(x)$ then the variable $F^{-1}(U)$, where $U$ is a random uniform variable between 0 and 1, also has CDF $F(x)$

$$X \sim F(x) \implies F^{-1}(U) \sim F(x)$$

**Example**: The exponential distribution is

$$f(x) = \lambda e^{-\lambda x} \implies F(x) = 1-e^{-\lambda x}$$

Using $F[F^{-1}(x)]=x$ We get

$$1-e^{-\lambda F^{-1}(x)} = x \implies \boxed{F^{-1}(x) = -\frac{\ln(1-x)}{\lambda}}$$

So if we evaluate a bunch of random uniform variables $U$ and evaluate $F^{-1}(U)$, they should be distributed according to $f(x)$ above


### 1.2 Using a Search Sort Algorithm

Sometimes $F(x)$ isn't invertible analystically. BUT

* $F(x)$ is always increasing with $x$

So it is necessarily invertible (there just might not be a formula for it).

$$f(x) = F_1e^{-\sqrt{x/E_1}} + F_2e^{-\sqrt{x/E_2}}$$



## 2: Use These Random Variables To Conduct an Experiment

* The amount of particles that enter a detector in 10s is a random variable $X$ with distribution 

$$f(x) = \frac{e^{-\lambda} \lambda^x}{x!}$$

* The energy deposited by each particle is a random variable $E$ with distribution

$$g(x) = F_1e^{-\sqrt{x/E_1}} + F_2e^{-\sqrt{x/E_2}}$$

The parameters are 
* $\lambda = 4$
* $F_1=1.3$ GeV$^{-1}$
* $F_2=1.4$ GeV$^{-1}$
* $E_1=0.1$ GeV
* $E_2=0.2$ GeV

