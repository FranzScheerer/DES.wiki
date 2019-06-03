If we choose b = 0, and a nonzero in y^2 = x^3 + ax + b (mod p) with a prime number p with p mod 4 = 3, we can easy calculate the number of points on the elliptic curve. The value is the prime plus one, (p + 1). 

We can find a prime p, such that (p+1)/4 is prime, too. In such a case all is fine. The so called cofactor h is smaller or equal four. If we multiply any base point G by 4 to get another base point G' and order of the subgroup of G', let's call it n, is now prime - perfect! 

It also works with a = 0, and b nonzero, if the greatest common divisor of 3 and p-1 is one, gcd(3, p-1) = 1. Now the number of points is also (p+1). We can choose a prime p, so that (p+1)/12 is a prime and G' = 12 G, again the subgroup of the point G' is prime. It can might be proven: https://math.stackexchange.com/questions/234837/prove-that-there-are-p1-points-on-the-elliptic-curve-y2-x3-1-over-m 

But a = 0, and b = 0 is a very bad choice. The signature becomes completely insecure, if a and b is zero modulo p with p mod 4 = 3 and (x,y) = d (1,1), we now can calculate  
<math> d =  x ^ {(p-2)(p+1)/4} \bmod p </math>
 
In fact the size of p is not important, but the size of n. It means the cofactor h might be larger as long as n remains large enough.
  
<cite>
Domain parameters
To use ECC, all parties must agree on all the elements defining the elliptic curve, that is, the domain parameters of the scheme. The field is defined by p in the prime case and the pair of m and f in the binary case. The elliptic curve is defined by the constants a and b used in its defining equation. Finally, the cyclic subgroup is defined by its generator (a.k.a. base point) G. For cryptographic application the order of G, that is the smallest positive number n such that {\displaystyle nG={\mathcal {O}}} {\displaystyle nG={\mathcal {O}}} (the point at infinity of the curve, and the identity element), is normally prime. Since n is the size of a subgroup of {\displaystyle E(\mathbb {F} _{p})} E(\mathbb {F} _{p}) it follows from Lagrange's theorem that the number {\displaystyle h={\frac {1}{n}}|E(\mathbb {F} _{p})|} h={\frac {1}{n}}|E(\mathbb {F} _{p})| is an integer. In cryptographic applications this number h, called the cofactor, must be small ( {\displaystyle h\leq 4} h\leq 4) and, preferably, {\displaystyle h=1} h=1. To summarize: in the prime case, the domain parameters are {\displaystyle (p,a,b,G,n,h)} (p,a,b,G,n,h); in the binary case, they are {\displaystyle (m,f,a,b,G,n,h)} (m,f,a,b,G,n,h).
(from Wikipedia 2019)
</site>