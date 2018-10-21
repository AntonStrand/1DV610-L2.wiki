## Test case 2.1, Dina todos syns inte utloggad
När man inte är inloggad så ska inte några todos visas.

### Förkrav
 - Du har befinner dig på [1dv610.antonstrand.se](http://1dv610.antonstrand.se/).

### Utförande:
 1. Se till att vara utloggad.

### Förväntat resultat:
 - Det finns ingen `Your todos`
 - Det finns inga todos

---

## Test case 2.2, Inloggad utan todos
Meddelande ska visas om användaren inte har några todos.

### Förkrav
 - Du har befinner dig på [1dv610.antonstrand.se](http://1dv610.antonstrand.se/).

### Utförande:
 1. Utför [Test case 4.10](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-410-successful-registration)
 2. Logga in med användaruppgifterna du valde.

### Förväntat resultat:
 - Det finns en fält med rubriken `Add a todo`
 - Det finns en rubrik där det står `Your todos`.
 - Under rubriken står texten `You don't have any todos yet.`.

---

## Test case 2.3, Inloggad med todos
Alla todos ska lista i ordningen nyast till äldst.

### Förkrav
 - Utför [Test case 2.2](#test-case-22-inloggad-utan-todos)

### Utförande:
 1. Skriv `Todo 1` i fältet `Task:`
 2. Tryck på `Add todo`
 3. Skriv `Todo 2` i fältet `Task:`
 4. Tryck på `Add todo`
 5. Skriv `Todo 3` i fältet `Task:`
 6. Tryck på `Add todo`

### Förväntat resultat:
 - Det finns en fält med rubriken `Add a todo`
 - Det finns en rubrik där det står `Your todos`.
 - Under rubriken listat dina todos i ordningen:
   1. `Todo 3`
   2. `Todo 2`
   3. `Todo 1`

---

## Test case 2.4, Todos finns kvar efter utloggning
Alla todos ska lista i ordningen nyast till äldst.

### Förkrav
 - Utför [Test case 2.3](#test-case-23-inloggad-med-todos)

### Utförande:
 1. Tryck på knappe `logout`
 2. Logga in med användaruppgifterna som användes i testet innan.

### Förväntat resultat:
 - Det finns en fält med rubriken `Add a todo`
 - Det finns en rubrik där det står `Your todos`.
 - Under rubriken listat dina todos i ordningen:
   1. `Todo 3`
   2. `Todo 2`
   3. `Todo 1`