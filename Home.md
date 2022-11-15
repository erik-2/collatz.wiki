# Collatz conjecture
Given the function f :

$$
f(n) = \begin{cases}
\frac{n}{2} &\text{if } n \equiv 0 \pmod{2}\\
3n+1 & \text{if } n\equiv 1 \pmod{2}
\end{cases}
$$

$$\begin{cases}
u_{i+1}(n) = f(u_i), \\
u_0(n) = n 
\end{cases}
$$ 


The conjecture is that for all integers n, the sequence u(n) will fall into the cycle 4-2-1.

# Goal of this software
It first began as an exercise to learn the Rust language and it turned out it was fun.

# Implementation

If one wants to check the Collatz/Syracuse conjecture, every sequence can be calculated. Actually, we do not need to compute the whole series. Assuming we have checked that the conjecture is true for all numbers below n, then if the sequence leads to a number below n, the conjecture is verified.
Therefore, we can omit checking all even numbers.


