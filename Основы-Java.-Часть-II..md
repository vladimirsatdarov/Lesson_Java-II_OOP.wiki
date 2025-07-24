# Основы Java. Часть II.
Вызов метода объекта осуществляется через точку:

```
// in class Human.java
public class Human {
        String name
        int age;
        boolean isCute;
}
```

```
// in class Main.java
Human dima = new Human();
System.out.println(dima.name); // null (по умолчанию, т.к. не задали значение)
```

Любой объект в Java наследуется (обладает свойствами) объекта `Object`. Поэтому у абсолютно всех объектов Java можно вызывать объекты класс `Object`.

```
// in class Main.java
System.out.println(dima.name); // guru.qa.Human@7382f612
```

Результат не тот, что ожидали. Чтобы сделать норм, надо переопределить метод  toString()  класса  Human  (Alt+Insert → toString() ), и тогда:

```
// in class Human.java
public class Human {
        String name
        int age;
        boolean isCute;
}

@Override  // переопределяем метод
    public String toString() {
        return "Human{" +
                "name='" + name + '\'' +
                ", age=" + age +
                ", isCute=" + isCute +
                '}';
    }
```

Тогда
```
// in class Main.java

 dima.name = "Dmitrii";
 dima.age = 34;
 dima.isCute = true;

 System.out.println(dima); // Human{name='Dmitrii', age=34, isCute=true}
```

## Инкапсуляция
В реальной жизни надо создавать объекты уже с каким-то состоянием. Дефолтное состояние, задаваемое Java (`null` ,  `0` ,  `False`) вынуждает в явном виде прописывать в коде `dima.name = "Dmitrii";` etc., чтобы объект имел смысл (не был пустым). Но так не делают — напрямую поля не модифицируют, а делают `private`.

```
 // in class Human.java
 public class Human {
        private String name
        private int age;
        private boolean isCute;
 ...
}
```

В таком случае и их вызов в программе осуществляется через Getter и Setter Alt+Insert → Getter and Setter и тогда появлятся методы

```
// in class Human.java
public String getName() {		//	public int getAge() {		//	public boolean isCute() {
     return name;			//	   return age;			//	    isCute;
}		   			//	}				//	}

public void setName(String name) { 	//	public void setAge(int age) {	//	public void setCute(boolean cute) {
     this.name = name;		 	//	    this.age = age;		//	    isCute = cute;
}		   			//	}				//	}
```

Таким образом обошли ограничение  private  и теперь:
```
// in class Main.java

 dima.setName("Dmitrii");
 dima.setAge(34);
 dima.setCute(true);

 System.out.println(dima); // Human{name='Dmitrii', age=34, isCute=true}
```

## Immutable объекты
Но это не идеально. Хорошие Java-объекты задают состояние при создании

Поскольку объекты кочуют между классами, то они должны быть неизменяемыми. Поэтому есть конструктор — способ передать в объект начальное состояние при создании
Alt+Insert → Constructor
```
// in class Human.java
public class Human {
        String name
        int age;
        boolean isCute;
}

public Human(String name, int age, boolean isCute) {	// public Human(String nameParam, int ageParam, boolean isCuteParam) {
	this.name = name;				// 	name = nameParam;
	this.age = age;					// 	age = ageParam;
	this.isCute = isCute;				// 	isCute = isCuteParam;
}
```

* название с большой буквы (в отличие от метода)
* this  — ссылка на этот объект (`class Human`)
можно и как в комментарии, но так не делают

В таком случае  Human dima = new Human();  работать не будет, т.к.  ()  в изначальном случае — тоже вызов конструктора по умолчанию (он «пустой»), просто его не было написано нами. Конструктор по умолчанию удаляется, если написан свой. Теперь для создания объекта надо:


 // in class Main.java
 Human dima = new Human(
                "Dima",
                34,
                true
        );


Но это само по себе не делает объект неизменяемым. Для этого надо добавить ключевое слово `final`:
```
// in class Human.java
public class Human {
    private final String name;
    private final int age;
    private final boolean isCute;
...
```

*для объектов:	 ссылка на объект не может меняться, присвоение (`=`) не будет работать
		 При этом сам объект может поменять состояние, если он mutable (`List`)
* для примитвов: они станут константами

В таком случае Setter перестанет работать

Теперь `Human dima = new Human(...)` всегда будет в заданном состоянии
Для «изменения» объекта надо создать новый объект
```
// in class Main.java
Human dima = new Human(	// этот объект больше не существует
                "Dima",
                34,
                true
        );

dima = new Human(	// это уже другой объект
                "Dima",
                35,
                true
        );
```

Можно также прописать метод внутри `class Human`, который будет возвращать новый объект
```
// in class Human.java
...
public Human incrementAge() {
return new Human(
         this.name,
         (this.age + 1),
         this.isCute
 );
}
...
```

```
// in class Main.java
Human dima = new Human(	// этот объект больше не существует
                "Dima",
                34,
                true
       );

dima = dima.incrementAge();
```

На практике для тестирования, если создаём какое-то поле в классе, то делаем его `final`


## Static
В Java есть возможность иметь статические методы и статические поля

```
 // in class Human.java
...
static void sayHello() {
    System.out.println("Hello, " + this.name + "!!!!!");	// работает
}

void sayHelloNonStatic() {
    System.out.println("Hello, " + this.name + "!!!!!");	// не работает
}
...
```
```
 // in class Main.java
dima.sayHelloNonStatic();	// можно вызвать
dima.sayHello();		// статические методы не для вызова из объектов

Human.sayHello()		// "функция" из class Human.java
```
Статические методы — это как просто функция.
Он не привязан ни к какому объекту класса и не знает ничего о состоянии какого-либо объекта (в нашем случае о `this.name`).
В статических методах доступны только статические переменные, причём надо задавать его через `final`, т.к. сколько бы объектов не создавали, значение `staticName` будет одинаковым (при замене значения, оно поменяется для всех объектов — а это плохо)

```
 // in class Human.java
...
private static final String staticName = "Human";		

static void sayHello() {
        System.out.println("Hello, " + staticName  + "!!!!!");	// норм
    }
...
```

## Передача параметров в методы и конструкторы
Типы передачи данных:
* по значению (создаётся копия)
* по адресу (как указатель на место в памяти, без копии). Более опасный метод

В Java всё всегда передаётся по значению
**НО**
Что является значением в Java применительно к конкретным типам:
* в примитивных типах хранится именно значение, например 24 для  int hours = 24; 
* для объектных / ссылочных типов данных: значение, которое хранится в переменной — это ссылка на место в памяти, где хранятся данные

```
// in class Human.java
void printSomeValues(int i, String str, List<String> list) {
    i = 100;
    list.add("selenide");
    System.out.println(	"int: "	     + i +
                	", string: " + str.toUpperCase() +
                	", list: "   + list);
}
```

```
 // in class Main.java

List<String> lectures = new ArrayList<>();
lectures.add("git");
lectures.add("java");
lectures.add("junit");

int hours = 12;
String hello = "Hello!";

dima.printSomeValues(
                hours,
                hello,
                lectures
        );

System.out.println("After method, int: " + hours);	// 12
System.out.println("After method, String: " + hello);	// Hello!
System.out.println("After method, List: " + lectures);	// [git, java, junit, selenide]
```

Печать после метода выдаст:
* Для `int`	:  `12`		, несмотря на то, что в методе присвоили `i = 100`; 
* Для `String`	:  `"Hello!"`	, несмотря на то, что в методе сделали	 `str.toUpperCase()`
* Для `List`	:  `[git, java, junit, selenide]`  — тип `List` изменяемый

```
// in class Main.java
List<String> lectures = new ArrayList<>();		 // изменяемый лист
lectures.add("git");
lectures.add("java");
lectures.add("junit");
List<String> lectures = List.of("git", "java", "junit"); // неизменяемый лист
```


### Коллекции
* `List` (список) — для хранения нескольких экземпляров одного типа данных
* `Set` (множество) — как  List , но не позволяет дубликатов
* `Map<String, Human>` — ключ-значение
Циклы устроены по-другому
* `Array` (массив)
у массива должна быть задана длина (в отличие от  List ):
`String[] lecturesArray = new String[3] // на 4 элемента`
Длину массива изменить нельзя (в отличие от `List`)

```
String[] lecturesArray = new String[] {"git", "java", "files", "junit"};
lecturesArray[0] = "git";
lecturesArray[1] = "java";
lecturesArray[2] = "files";
lecturesArray[3] = "junit";

int[] intArray0 = new int[] {1,2,3};
int[] intArray1 = new int[] {1,2,3};

int[][] biArray0 = new int[][] {		// двумерный массив
        intArray0,
        intArray1
};
int[][] biArray1 = new int[][] {
        intArray0,
        intArray1
};

int[][][] threeArray = new int[][][] {	// трёхмерный массив
        biArray0,
        biArray1
};
```

## Циклы

```
System.out.println(lecturesArray)	// выдаст hash

for (int i = 0; i < lecturesArray.length ; i++) {
    System.out.println(lecturesArray[i]);
}
```

```
for (String lectureName : lecturesSet) {
//  (переменная подходящего типа данных) : источник данных)
// работает, пока массив не закончится

    if (!lectureName.startsWith("j")) {
	// break; 			// прервать цикл
        continue;			// если усл. выполняется, то go to след. итерация
    }
    System.out.println(lectureName);
    return;				// выход из метода
}
```

```
int i = 0;
while (i < lecturesArray.length) {
    System.out.println(lecturesArray[i]);
    i++;
}
```

# [Дополнительное занятие «ООП на примере Java»](https://www.youtube.com/watch?v=UufkoVcMnX8)
Наследование
Нужно для:
* не дублировать код (возможность пользоваться данными из суперкласса)
* получить возможно узнать, какие действия должны выполнять объекты суперкласса
* вынести общие методы в суперкласс

Чтобы `class MasterCard` мог использовать функционал `class Card`:
`class Card` в данном случае — суперкласс

```
public class MasterCard extends Card {
```

### Абстрактные классы
Для примера с картами: у каждой конкретной карты своё исполнение того, как конкретно должна происходить оплата. Эта конкретная реализация будет осуществляться в каждом конкретном классе.
Поэтому в классе-наследнике используется `abstract`, а в наследуемых классах надо сделать Implement Method

```
public abstract class Card {

    abstract void payInCountry(Country country, int amount);
}
```

```
public class MasterCard extends Card {
    @Override
    void payInCountry(Country country, int amount) {
        
    }
}
```

Нельзя создавать объекты абстрактных классов

```
public class Main {
    public static void main(String[] args) {
        Card masterCard = new Card();		// неправильно
        Card masterCard = new MasterCard();	// правильно
    }
}
```

Объект `Card masterCard` более высокого класса, чем `MasterCard()`.

Если для любой карты метод работает одинаково, то метод может быть и не абстрактным внутри абстрактного класса

```
public abstract class Card {

    PaymentSystem paymentSystem;

    PaymentSystem getPaymentSystem() {
        return paymentSystem;
    }

    abstract void payInCountry(Country country, int amount);
}
```

## Инкапсуляция
Модификаторы доступа к объектам
* public  — чтобы был доступ из других классов


// in class Main

public class Main {
    public static void main(String[] args) {
        Card masterCard = new MasterCard();
        masterCard.balance = 100;		// плохо, т.к. имеем прямой доступ
        System.out.println(masterCard.getPaymentSystem());
    }
}


Чтобы не иметь прямой доступ используется инкапсуляция
* protected  —
* private  —

```
// in class Card
    protected public String cardHolder;
    protected public int balance;
    protected public String cardNumber;
    protected public PaymentSystem paymentSystem;
```

Теперь из `class Main` не будет доступа к переменным (в том числе `int balance`) 
Чтобы доступ был, используем Alt+Insert → Getter and Setter. Теперь  class Card  как будто создал «публичный API» для взаимодействия с ним (мы знаем, как взаимодействовать с ним, но не знаем, как он работает)
Тогда в `class Main`: 

```
// in class Main

public class Main {
    public static void main(String[] args) {
        Card masterCard = new MasterCard();
        masterCard.setBalance(100);
        System.out.println(masterCard.getPaymentSystem());
    }
}
```

А в `class Card` уже будут сделаны все необходимые проверки

```
// in class Card

    public void setBalance(int balance) {
        if (balance < 0)
            return;
        else {
            System.out.println("added balance: " + balance);
            this.balance = balance;
        }
    }
```

Для этого и нужна инкапсуляция: скрытие данных, чтобы с ними нельзя было работать напрямую. А под капотом должна быть реализована вся логика.

Чем меньше публичный API, тем лучше.

## Полиморфизм
Полиморфный код — код, который не нужно менять в случае изменения объекта, с которым он работает (код, который делает одинаковое для разных объектов, унаследованных от одного супертипа).

```
public class MasterCard extends Card {					//	public class UnionPayCard extends Card {	
    public MasterCard() {						//
        super(PaymentSystem.MASTERCARD);				//
    }									//

    protected boolean isCountryValidForThisCard(Country country) {	//	protected boolean isCountryValidForThisCard(Country country) {
        return true;    						//	    if(country == Country.CN)
        								//	        return true;
        								//	    else
        								//	        return false;
    }
}
```

```
public class Main {
    public static void main(String[] args) {
        Card masterCard = new MasterCard();
        masterCard.setBalance(100);
        masterCard.payInCountry(RU, 75);
        System.out.println(masterCard.getBalance());	// 25 (for MasterCard), 100 (for UnionPayCard)
    }
}
```

Наш код в данном случае не полиморфен (зависит от типа карты)

```
public static void invoke(Card card) {
        card.setBalance(100);
        card.payInCountry(RU, 75);
        System.out.println(card.getBalance());
}
```

А этот код уже полиморфен (принимает любую карту)

### Interface
Максимальное отделения публичного API класса от его реализации
В интерфейсе описываем, какое поведение будет у объектов, которые будут его наследовать.
В интерфейсе просто определяем поведение (без описания метода)

```
// было в class Card
public void payInCountry(Country country, int amount) {
        if(isCountryValidForThisCard(country) && isBalanceGreaterOrEqualThan(amount)) {
            balance = balance - amount;
            System.out.println("Accepted");
        }
    }
```

```
// стало в interface ICard
public interface ICard {
    public void payInCountry(Country country, int amount);
}
```

Подключение:
`public class MasterCard extends Card implements ICard {`# # 