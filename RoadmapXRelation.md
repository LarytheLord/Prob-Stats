# 2-3 Day Crash Course: Probability & Statistics for Your Exam + Quant Finance Connections

With limited time, let's focus on high-yield topics. I'll explain core concepts and show you exactly how they matter in quantitative finance.

## Day 1: Probability Foundations

### 1. Basic Probability (2-3 hours)

**Core formulas you MUST know:**
- P(A ∪ B) = P(A) + P(B) - P(A ∩ B)
- P(A|B) = P(A ∩ B) / P(B) (Conditional probability)
- Bayes' Theorem: P(A|B) = P(B|A)P(A) / P(B)

**Quant Finance Connection:**
- **Conditional probability**: "What's the probability the market goes up given that the Fed raised rates?" This is P(Market Up | Rate Hike).
- **Bayes' Theorem**: Used in Bayesian statistics to update beliefs about market conditions as new data arrives. If you have a trading signal with 70% accuracy, Bayes helps you calculate the true probability of profit given the signal.

**Exam tip**: Practice problem types from your notes - coin tosses, card drawing, defective items. The math is the same whether it's cards or option pricing.

### 2. Random Variables (3-4 hours)

**Discrete Random Variables:**
- PMF: P(X = x) gives probability of specific outcomes
- E(X) = Σ x·P(x) (expected value)
- Var(X) = E(X²) - [E(X)]²

**Continuous Random Variables:**
- PDF: f(x) where ∫f(x)dx = 1
- E(X) = ∫ x·f(x)dx
- CDF: F(x) = P(X ≤ x)

**Quant Finance Connection:**
- **Expected Value = Expected Return**: If you have a 60% chance of making $100 and 40% chance of losing $50, E(X) = 0.6(100) + 0.4(-50) = $40. This is your edge.
- **Variance = Risk**: Two strategies might have the same expected return, but different variances. Lower variance = less risky. This is why portfolio managers obsess over volatility.
- **PDF/CDF**: Stock returns are modeled as continuous random variables. The CDF tells you "what's the probability my portfolio loses more than 10%?"

### 3. Key Distributions (2-3 hours)

**Binomial (n trials, success/failure):**
- P(X = k) = C(n,k) · p^k · (1-p)^(n-k)
- Mean = np, Variance = np(1-p)

**Normal Distribution (the most important one):**
- Bell curve: μ (mean), σ (standard deviation)
- 68-95-99.7 rule
- Z-score: z = (x - μ)/σ

**Poisson (rare events):**
- P(X = k) = (λ^k · e^(-λ)) / k!
- Mean = Variance = λ

**Quant Finance Connection:**
- **Binomial**: Models option pricing in discrete time steps (binomial tree model - Cox-Ross-Rubinstein). Also used for credit defaults: "Out of 100 bonds, how many will default?"
- **Normal Distribution**: The foundation of modern finance. Black-Scholes assumes returns are normally distributed. Stock prices are log-normal. Almost everything in quant finance starts here.
- **Poisson**: Models rare events like defaults, crashes, or high-frequency trades arriving at an exchange. "How many market crashes occur per decade?"

**Critical insight**: In reality, financial returns have **fat tails** (more extreme events than normal distribution predicts). This is why 2008 happened. The normal distribution is a useful approximation but dangerous if taken literally.

## Day 2: Statistics & Relationships

### 4. Central Tendency & Dispersion (1-2 hours)

**Mean, Median, Mode:**
- Mean = Σx/n
- Median = middle value
- Mode = most frequent

**Standard Deviation & Variance:**
- Sample variance: s² = Σ(x - x̄)² / (n-1)
- SD = √variance

**Quant Finance Connection:**
- **Mean return**: Average performance of a strategy
- **Median**: Better than mean when you have outliers. Hedge funds report median returns to avoid distortion from one huge month.
- **Standard Deviation = Volatility**: The single most important risk metric. Annual volatility of S&P 500 ≈ 15-20%. High volatility = risky asset.
- **Sharpe Ratio**: (Return - Risk-free rate) / Standard Deviation. Measures return per unit of risk. This is how professional traders evaluate strategies.

### 5. Correlation & Regression (2-3 hours)

**Correlation coefficient (r):**
- r = Σ[(x - x̄)(y - ȳ)] / [√Σ(x - x̄)² · √Σ(y - ȳ)²]
- Range: -1 to +1
- r = 0: no linear relationship
- r = ±1: perfect linear relationship

**Regression line:**
- y = a + bx
- Slope b = Σxy - nx̄ȳ / Σx² - nx̄²
- Intercept a = ȳ - bx̄

**Spearman's rank correlation:**
- ρ = 1 - [6Σd²] / [n(n²-1)]
- Used when relationship isn't linear

**Quant Finance Connection:**
- **Correlation**: The heart of portfolio theory. If two stocks have correlation +1, they move together (no diversification benefit). If correlation is -1, perfect hedge. Most stocks have correlation +0.3 to +0.7.
- **Regression**: 
  - **Beta**: If you regress stock returns against market returns, the slope is beta. Beta > 1 = stock is riskier than market. Beta < 1 = defensive stock.
  - **Factor models**: Regress returns on multiple factors (size, value, momentum) to understand what drives performance.
  - **Pairs trading**: Find two stocks with high correlation, when they diverge, bet on convergence.

**Real example**: If AAPL and MSFT have correlation 0.75, and you hold both, you're less diversified than you think. In a crash, they'll likely both drop.

### 6. Curve Fitting (1-2 hours)

**Least Squares Method:**
- Minimize Σ(y_actual - y_predicted)²
- Fit lines: y = a + bx
- Fit parabolas: y = a + bx + cx²
- Fit exponentials: y = ae^(bx)

**Quant Finance Connection:**
- **Yield curves**: Fit a curve to bond yields at different maturities. This helps price bonds and predict recessions (inverted yield curve).
- **Volatility surface**: Fit implied volatility as a function of strike price and time to maturity for options.
- **Backtesting**: When you fit a trading strategy to historical data, you're doing curve fitting. **Danger**: Overfitting makes strategies look great in backtest but fail in real trading.

**Critical warning**: Curve fitting is dangerous in trading. Just because you can fit a curve doesn't mean the relationship is real or will persist. This is how most retail traders blow up.

## Day 3: Practice & Exam Strategy

### High-Yield Exam Topics (Based on your GTU paper)

**Focus areas:**
1. **Probability calculations** (coin tosses, dice, cards, sampling)
2. **Distribution problems** (binomial, normal, Poisson)
3. **Correlation & regression** (given data, find r, find regression line)
4. **Curve fitting** (least squares for line/parabola)
5. **Central tendency** (mean, median, SD, variance)

### Problem-Solving Framework

**For probability problems:**
1. Identify the sample space
2. Define the event clearly
3. Check if events are independent
4. Apply appropriate formula

**For distribution problems:**
1. Identify which distribution (binomial/normal/Poisson)
2. Extract parameters (n, p for binomial; μ, σ for normal)
3. Calculate using formula or z-table

**For correlation/regression:**
1. Make a table with x, y, xy, x², y²
2. Calculate sums
3. Plug into formula
4. Interpret result

### Practice Priority

**From your notes, do these problems:**
- Unit 1: Methods 1-4 (conditional probability, Bayes)
- Unit 2: Methods 1-2 (binomial, Poisson)
- Unit 3: Method 6-7 (correlation, regression)
- Unit 5: Method 1-2 (curve fitting)
- W-19 GTU paper: Do the entire paper under timed conditions

## Key Formulas Cheat Sheet

**Memorize these:**
- P(A|B) = P(A∩B)/P(B)
- Bayes: P(A|B) = P(B|A)P(A)/P(B)
- Binomial: P(X=k) = C(n,k)·p^k·(1-p)^(n-k)
- Normal: z = (x-μ)/σ
- Correlation: r = Σ[(x-x̄)(y-ȳ)] / [√Σ(x-x̄)²·√Σ(y-ȳ)²]
- Regression: b = [nΣxy - ΣxΣy] / [nΣx² - (Σx)²]
- Variance: Var(X) = E(X²) - [E(X)]²

## Realistic Expectations

With 2-3 days, you can:
- Learn enough to pass your exam (focus on problem patterns)
- Understand the basic intuition behind concepts
- See how these connect to quant finance at a high level

You **cannot**:
- Develop deep intuition (that takes months)
- Become ready for quantitative trading (that's a 1-2 year journey minimum)
- Master all the edge cases and subtleties

## After Your Exam

If you're serious about quant:
1. **Code everything**: Implement these distributions in Python
2. **Read "Quantitative Trading" by Ernest Chan** - shows you how these concepts actually get used
3. **Learn time series analysis** - the next level of statistics for finance
4. **Study options pricing** - where probability theory becomes money

The good news: you're learning the right foundation. Every quant trader uses these concepts daily. The bad news: there's a massive gap between understanding the theory and applying it profitably in markets.

Focus on passing your exam now. But know that real quantitative finance requires:
- Much deeper probability/statistics
- Programming skills
- Market microstructure knowledge
- Machine learning
- Risk management
- And honestly, a lot of failure and learning from mistakes

Would you like me to work through specific problem types from your notes or clarify any concepts?
