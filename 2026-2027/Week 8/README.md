# Rust: `Rc`, `RefCell` и `HashMap::entry()`

Материал от упражнението по Rust. Целта е да разберем как работят **споделената собственост**, **вътрешната изменяемост** и **добавянето на стойности в `HashMap`**.

## 1. `Rc<T>` — споделена собственост

Обикновено стойността в Rust има един собственик. `Rc<T>` (*Reference Counted*) позволява няколко собственици да сочат към **една и съща стойност**.

- `Rc::new(value)` създава споделена стойност.
- `Rc::clone(&value)` добавя собственик, **без да клонира самата стойност**.
- `Rc::strong_count(&value)` връща броя на силните препратки.

```rust
use std::rc::Rc;

fn main() {
    let number = Rc::new(42);
    let first = Rc::clone(&number);
    let second = Rc::clone(&number);

    assert_eq!(Rc::strong_count(&number), 3);
    assert_eq!(*first, 42);
    assert!(Rc::ptr_eq(&first, &second));
}
```

> `Rc<T>` е за еднонишков код и сам по себе си **не позволява промяна** на споделената стойност през обикновена споделена референция.

## 2. `RefCell<T>` — вътрешна изменяемост

`RefCell<T>` позволява да променяме вътрешна стойност дори когато имаме само споделена референция. За разлика от обикновеното заемане, правилата се проверяват **по време на изпълнение**:

- `borrow()` — споделен достъп за четене;
- `borrow_mut()` — изключителен достъп за промяна.

```rust
use std::cell::RefCell;

fn main() {
    let counter = RefCell::new(0);

    *counter.borrow_mut() += 1;
    assert_eq!(*counter.borrow(), 1);
}
```

Не можем едновременно да държим активен `borrow()` и да извикаме `borrow_mut()` за същата клетка — това предизвиква `panic`. За безопасен опит без `panic` съществуват `try_borrow()` и `try_borrow_mut()`.

## 3. `Rc<RefCell<T>>` — споделено и изменяемо състояние

Комбинацията е полезна, когато **няколко собственици** трябва да виждат и променят **една стойност**.

```rust
use std::cell::RefCell;
use std::rc::Rc;

fn main() {
    let counter = Rc::new(RefCell::new(0));
    let a = Rc::clone(&counter);
    let b = Rc::clone(&counter);

    *a.borrow_mut() += 2;
    *b.borrow_mut() += 3;

    assert_eq!(*counter.borrow(), 5);
}
```

Тук `a`, `b` и `counter` сочат към **един и същ** `RefCell<i32>`.

## 4. `HashMap::entry()` — работа с налични и липсващи ключове

`entry()` позволява да обработим ключ, независимо дали вече съществува:

- `or_insert(value)` — добавя стойност само ако ключът липсва;
- `or_insert_with(|| ...)` — създава стойност при нужда;
- `and_modify(|value| ...)` — променя стойността, ако ключът е наличен.

Пример: броене на срещанията на думи.

```rust
use std::collections::HashMap;

fn main() {
    let words = ["rust", "go", "rust", "rust", "go"];
    let mut counts = HashMap::new();

    for word in words {
        *counts.entry(word).or_insert(0) += 1;
    }

    assert_eq!(counts["rust"], 3);
    assert_eq!(counts["go"], 2);
}
```

Същата идея с `and_modify()`:

```rust
use std::collections::HashMap;

fn main() {
    let mut counts = HashMap::new();

    counts.entry("rust").and_modify(|n| *n += 1).or_insert(1);
    counts.entry("rust").and_modify(|n| *n += 1).or_insert(1);

    assert_eq!(counts["rust"], 2);
}
```

---

## Въпроси за самопроверка

**1. Каква е разликата между `Rc::clone(&value)` и `value.clone()` за стойност като `String`?**

<details>
<summary>Покажи отговора</summary>

`Rc::clone()` добавя още един собственик на същата алокация. `String::clone()` създава независимо копие на текста.

</details>

**2. Какъв ще бъде резултатът от `Rc::strong_count(&x)`?**

```rust
let x = std::rc::Rc::new(10);
let y = std::rc::Rc::clone(&x);
let z = std::rc::Rc::clone(&y);
drop(z);
println!("{}", std::rc::Rc::strong_count(&x));
```

<details>
<summary>Покажи отговора</summary>

`2` — остават `x` и `y`.

</details>

**3. Защо не можем просто да използваме `Rc<i32>`, ако няколко собственици трябва да увеличават числото?**

<details>
<summary>Покажи отговора</summary>

`Rc` дава споделена собственост, но не и вътрешна изменяемост. В еднонишков код можем да използваме `Rc<RefCell<i32>>`.

</details>

**4. Каква е разликата между `borrow()` и `borrow_mut()`?**

<details>
<summary>Покажи отговора</summary>

`borrow()` осигурява споделено четене; `borrow_mut()` — изключителен достъп за промяна. `RefCell` проверява съвместимостта на активните заемания по време на изпълнение.

</details>

**5. Компилира ли се този код и какво се случва при изпълнение?**

```rust
use std::cell::RefCell;

fn main() {
    let value = RefCell::new(5);
    let read = value.borrow();
    let mut write = value.borrow_mut();
    *write += 1;
    println!("{}", *read);
}
```

<details>
<summary>Покажи отговора</summary>

Кодът се компилира, но `borrow_mut()` предизвиква `panic`, защото `read` все още държи активно споделено заемане.

</details>

**6. Какъв е крайният резултат от следния код?**

```rust
use std::cell::RefCell;
use std::rc::Rc;

fn main() {
    let x = Rc::new(RefCell::new(1));
    let y = Rc::clone(&x);
    *y.borrow_mut() += 4;
    println!("{}", x.borrow());
}
```

<details>
<summary>Покажи отговора</summary>

`5` — `x` и `y` сочат към една и съща стойност.

</details>

**7. Какво ще стане при повторно извикване на `or_insert()` за вече съществуващ ключ?**

<details>
<summary>Покажи отговора</summary>

Съществуващата стойност се запазва. `or_insert()` връща mutable референция към нея, без да я заменя.

</details>

**8. Кога е полезно `or_insert_with()` вместо `or_insert()`?**

<details>
<summary>Покажи отговора</summary>

Когато изчисляването или създаването на стойността е скъпо: closure-ът на `or_insert_with()` се изпълнява само ако ключът липсва.

</details>

**9. Какво ще съдържа `visits`?**

```rust
use std::collections::HashMap;

fn main() {
    let mut visits = HashMap::new();
    visits.entry("home").and_modify(|n| *n += 1).or_insert(1);
    visits.entry("home").and_modify(|n| *n += 1).or_insert(1);
    visits.entry("about").and_modify(|n| *n += 1).or_insert(1);
    println!("{:?}", visits);
}
```

<details>
<summary>Покажи отговора</summary>

`"home"` има стойност `2`, а `"about"` — `1`. Редът на извеждане в `HashMap` не е гарантиран.

</details>

**10. Може ли да използваме `Rc<RefCell<T>>` за споделено състояние между няколко нишки?**

<details>
<summary>Покажи отговора</summary>

Не. `Rc` и `RefCell` не са предназначени за споделяне между нишки. Често се използва `Arc<Mutex<T>>`.

</details>

---

## Малка задача за упражнение

Реализирайте структура `CounterRegistry`, която съхранява именувани броячи в `HashMap<String, Rc<RefCell<usize>>>`.

Тя трябва да предоставя:

```rust
fn get_or_create(&mut self, name: &str) -> Rc<RefCell<usize>>;
fn increment(&self, name: &str) -> Option<usize>;
```

`get_or_create` създава брояч със стойност `0`, ако няма такъв, или връща нов `Rc` към съществуващия. `increment` увеличава само съществуващ брояч и връща новата му стойност; при липсващ ключ връща `None`.

<details>
<summary>Подсказка</summary>

Комбинирайте `entry().or_insert_with(...)` с `Rc::clone()` в първия метод, а `get()` и `borrow_mut()` — във втория.

</details>

## Допълнително четиво

- [The Rust Book: `Rc<T>`](https://doc.rust-lang.org/book/ch15-04-rc.html)
- [The Rust Book: `RefCell<T>`](https://doc.rust-lang.org/book/ch15-05-interior-mutability.html)
- [The Rust Book: `HashMap`](https://doc.rust-lang.org/book/ch08-03-hash-maps.html)

> **Важно:** Отговорите са скрити с `<details>` и `<summary>`. GitHub ги показва като разгъващи се секции.
