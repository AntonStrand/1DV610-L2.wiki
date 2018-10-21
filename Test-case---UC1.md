## Test case 1.1, Todo fältet finns inte utloggad

### Förkrav
 - Du har befinner dig på [1dv610.antonstrand.se](http://1dv610.antonstrand.se/).

### Utförande:
 1. Se till att vara utloggad.

### Förväntat resultat:
 - Det finns inget fält för att lägga till en todo.

---

## Test case 1.2, Lägg till en ny todo

### Förkrav
 - Du har utfört [Test case 1.7](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-17-successful-login-with-correct-username-and-password) på [1dv610.antonstrand.se](http://1dv610.antonstrand.se/).

### Utförande:
1. Skriv `Testa todo` i fältet `Task:`
2. Tryck på `Add todo`

### Förväntat resultat:
 - `Task`-fältet töms
 - En ny todo med texten `Testa todo` visas längst upp under titeln `Your todos`

---

## Test case 1.3, Lägg till en ny todo med `enter`

### Förkrav
   - Du har utfört [Test case 1.7](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-17-successful-login-with-correct-username-and-password) på [1dv610.antonstrand.se](http://1dv610.antonstrand.se/).

### Utförande:
1. Skriv `Testa enter todo` i fältet `Task:`
2. Tryck på din `enter`-tangent på tangentbordet.

### Förväntat resultat:
 - `Task`-fältet töms
 - En ny todo med texten `Testa enter todo` visas längst upp under titeln `Your todos`

---

## Test case 1.4, Kan inte lägga till en tom todo

### Förkrav
   - Du har utfört [Test case 1.7](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-17-successful-login-with-correct-username-and-password) på [1dv610.antonstrand.se](http://1dv610.antonstrand.se/).

### Utförande:
1. Lämna fältet `Task:` tomt
2. Tryck på `Add todo`

### Förväntat resultat:
 - Todo-listan är oförändrad.

---

## Test case 1.5, Ignorera todos med bara whitespace

### Förkrav
   - Du har utfört [Test case 1.7](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-17-successful-login-with-correct-username-and-password) på [1dv610.antonstrand.se](http://1dv610.antonstrand.se/).

### Utförande:
1. Tryck på mellan slag 4 gånger i `Task:`-fältet.
2. Tryck på `Add todo`

### Förväntat resultat:
 - Todo-listan är oförändrad.

---

## Test case 1.5, Ignorera taggar

### Förkrav
   - Du har utfört [Test case 1.7](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-17-successful-login-with-correct-username-and-password) på [1dv610.antonstrand.se](http://1dv610.antonstrand.se/).

### Utförande:
1. Skriv in `<b>hej</b>``Task:`-fältet.
2. Tryck på `Add todo`

### Förväntat resultat:
 - En ny todo med texten `hej` utan `<b></b>` visas.

