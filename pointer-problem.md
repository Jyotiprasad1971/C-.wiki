it is meant as (2 * (*b)), because he already changed the value of *a with *a+*b

imagine *a = 4, *b=5;

*a = *a + *b ; => *a = 9;

so now thw result of a - b will not be correct so subtracting b 2 times will solve the problem, as a has b in it already.

*b = abs (*a - (2 * (*b));

*b = abs (9 - (2 * (5));

*b = abs (9 - (10));

*b = abs (-1);

*b = 1;