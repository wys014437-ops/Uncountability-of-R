Here, we're gonna prove $\mathbb{R}$ is uncountable by means of uncountability of $2^\mathbb{N}$

>[!note] Lemma
>$2^\mathbb{N}$ is uncountable

>[!tip] Idea
By contradiction, assume $2^\mathbb{N}$ is countable. Then it consists of $\{A_1,A_2,A_3,\dots\}$
>![[Pasted image 20260907211326.png||200]]
where $1$ means that the number belongs to the set, and $0$ stands for the other way around
Let's construct a set $B$ different from all the $A_i$ above by flipping all the entry in the diagonal: If entry is $1$, $B$ leave the number out of $B$. If entry is $0$, $B$ include the corresponding figure in $B$

Assume, by contradiction, $2^\mathbb{N}$ is countable. Therefore, $2^\mathbb{N}$ can be expressed as 
$$
2^\mathbb{N}=\{A_1,A_2,\dots ,A_n,\dots\}
$$
Construct $B=\{k\in \mathbb{N}:k\notin A_k\}\subseteq2^\mathbb{N}$
Hence, there exist some $A_n$, s.t. $B=A_n$
If $n\in A_n$, $n\not\in B$. Contradiction
If $n\not\in A_n$, $n\in B$. Contradiction


>[!note] Theorem
>$\mathbb{R}$ is uncountable

>[!idea] General Plan
>We construct two bijective mapping between the following sets:
>$\mathbb{R}\to(0,1)$
>$2^\mathbb{N}\to(0,1)$
>Then, $\mathbb{R}\text{ and }2^\mathbb{N}$ are equiv. and $\mathbb{R}$ is uncountable without argument
>Task 1: show there exist a bijective mapping between $2^\mathbb{N}$ and $(0,1)$
>By Sch-B Th'm, it can be simplified to finding the following mapping:
>1-1 mapping: $2^\mathbb{N}\to(0,1)$
>1-1 mapping: $(0,1)\to2^\mathbb{N}$
>Task 2: Construct a mapping from $\mathbb{R}$ to $(0,1)$


>[!tip] The first mapping
>Let $A$ be any element in $2^\mathbb{N}$
>$\alpha=0.a_1a_2a_3\dots a_n\dots$
>where $a_j=2$ if $j\in A$, $a_j=4$ if $a_j\not\in A$
>The mapping $T(A)=\alpha$ is 1-1 obviously, for $\alpha$ can be seen as an indicator of elements in $A$

Formal Pf.
Left to be complete

>[!tip] The second mapping
>Let $a\in(0,1)$
>$a$ has its binary form $$a=0.a_1a_2a_3\dots a_n\dots(a=\frac{1}{2}a_1+ \frac{1}{4}a_2+\frac{1}{8}a_3+\dots\text{ in decimal})$$
>
>It is hoped that the binary form could be unique:
>If $a$ can be expressed explicitly by finite $1$ digits: We take that form. Binary form of $a$ is unique after then
>If $a$ can only be approximated by infinite $1$ digits: No worries about it, since the expression must be unique
>(Why?)
>
>Here, a 1-1 mapping from $a$ in decimal to $a$ in binary form is constructed. The process of constructing mapping from $a$ in binary form to $2^\mathbb{N}$ is trivial: set the mapping as an "indicator"
>$f(a)=\mathcal{A}$, where $\mathcal{A}=\{ j\in \mathbb{N}:a_j=1 \}$ 

Formal pf. is also left to be finished here

>[!question] Binary form
>When translate $a$ to its binary form $$\alpha=0.\alpha_1\alpha_2\alpha_3\dots$$
>We derive $\alpha$ by such manner: Iterate through $\alpha_1,\alpha_2,\alpha_3,\dots ,\alpha_n,\dots$ in order, and always take value of $\alpha_k$ by possibly largest number(If taking $a_k=1$ is feasible, we take $a_k=1$)
>Under the above manner, $\alpha$ is always unique:
>If $\alpha$ has finite digits, it should be unique
>If $\alpha$ has infinite digits, it should be unique as well. Since if there exists two different binary form of $a$, $\alpha$ and $\beta$. Going through $\alpha_1$ to $\alpha_\infty$ Let the decimal place where $\alpha$ and $\beta$ started to make discrepancy be $k$($\alpha_k=1$ and $\beta_k=0$ WLOG). $\beta$ should have its digits after $k$ always larger than $\alpha$ by $1$ to make up for its lose in $k$ digit, which is not possible.  



>[!tip] Bijective map from $\mathbb{R}\to(0,1)$
![[Pasted image 20260907221119.png||500]]
In this image,we connect $(0,1)$ and an arbitrary point by a line. The location where the line intersects with the circle lies the desired result in $(0,1)$
By computation, $f(x)= -\frac{1}{\pi}\tan^{-1}x+\frac{1}{2}$

Formal proof:
$$
\text{Define }f:\mathbb{R}\to(0,1), f(x)=-\frac{1}{\pi}\tan^{-1}x+\frac{1}{2}
$$
Since $-\frac{1}{\pi}\tan^{-1}x+\frac{1}{2}\in(0,1)$, $f$ is well-defined
For any $y\in(0,1)$, choose $x=\tan[\pi(\frac{1}{2}-y)]$, hence $f(x)=y$.$f$ is onto
If $f(x)=f(y)$, $\tan^{-1}x=\tan^{-1}y$. Then $x=y$ by the monotonicity. Therefore, $f$ is $1-1$
Hence, there exists a bijective mapping $f:\mathbb{R}\to(0,1)$. 

