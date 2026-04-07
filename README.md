Exercice 1 – Palindrome : les indices i et j sont incrémentés/décrémentés à l'envers → j++ devrait être j-- et i-- devrait être i++.
Exercice 2 – Anagram : la boucle for (int i = 0; i <= s1.length(); i++) fait un <= au lieu de <, ce qui provoque un StringIndexOutOfBoundsException.
Exercice 3 – BinarySearch : la condition while (low < high) devrait être while (low <= high), sinon l'élément en position high n'est jamais trouvé.
Exercice 5 – RomanNumeral : la boucle for (int i = 0; i <= symbols.length; i++) fait <= au lieu de <, provoquant un ArrayIndexOutOfBoundsException. Aussi, la condition while (n > values[i]) devrait être while (n >= values[i]).
Exercice 6 – FizzBuzz : la condition if (n <= 1) devrait être if (n <= 0) pour autoriser n = 1.Pour Exo6, chaque if contient une seule condition atomique. Branch Coverage == Condition Coverage. Les mêmes tests s'appliquent.
