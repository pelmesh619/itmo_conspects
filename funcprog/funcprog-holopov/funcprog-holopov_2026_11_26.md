## Лекция 7. Do-нотация, монады `Reader`, `Writer` и `IO`

### Do-нотация

В прошлом примере монады `Identity` использовались для упаковки

```hs
ghci> example1 = plusOneM 5 >>= plusOneM >>= plusOneM
ghci> example1
Identity {runIdentity = 8}
```

Если же нужно сохранить промежуточные результаты, то можно представить это выражение в таком виде:

```hs
ghci> example2 = plusOneM 5 >>= (\x -> plusOneM x >>= \y -> plusOneM y >> return (x,y))
ghci> example2
Identity {runIdentity = (6,7)}
```

Здесь на каждом применении оператора `>>=` стрелка Клейсли `plusOneM` оборачивается в лямбда-функцию, замыкая промежуточные значения `x`, равный значению, упакованному в `plusOneM 5`, и `y`, равный значению, упакованному в `plusOneM 5 >>= plusOneM`,  что позволяет вернуть значение `return (x,y)`, которое равно монаде `Identity` с кортежом из `x` и `y`

Такая запись довольно громоздкая, но ее можно упростить с помощью переносов строк:

```hs
example3 =
  plusOneM 5 >>= \x ->
    plusOneM x >>= \y ->
      plusOneM y
        >> return (x, y)
```

Или же воспользоваться нотацией `do`, которая позволяет убрать операторы `>>=` и `>>`

```hs
example4 = do
  x <- plusOneM 5
  y <- plusOneM x
  plusOneM y
  return (x, y)
```

Результат нотации `do` является монадическим значение, которое формируется по таким правилам:

* Выражения вида `x <- m` превращаются в операцию связывания `m >>= \x ->`, где `m` - это монадическое значение, а `x` - значение, которое было упаковано внутри `m`
* Выражения вида `m` превращаются в операцию упрощенного связывания `m >>`, таким образом, не сохраняя полученное значение внутри `m`, но при этом сохраняя побочный эффект
* Выражения вида `let y = x` превращаются в `let y = x in`, таким образом, значение `y` становится доступным во всех последующих строках
* Последняя строка должна иметь только выражение вида `m`

---

Рассмотрим монады для некоторых типов:

*   Для типа `Maybe` монада выглядит так:

    ```hs
    instance Monad Maybe where
      Nothing >>= _ = Nothing
      Just x  >>= k = k x
    ```

    Здесь, если оператор связывания применяется к `Nothing`, то `Nothing` передается дальше по цепочке, пропуская другие вычисления

*   Для типа `Either` монада выглядит так:

    ```hs
    instance Monad (Either e) where
      Left e  >>= _ = Left e
      Right x >>= k = k x
    ```

    Здесь аналогично, если оператор связывания применяется к `Left`, что несет в себе побочный эффект в виде ошибки, то `Left` передается дальше по цепочке

    Например, стрелка Клейсли `half`, которая делит число на 2, если оно четное:

    ```hs
    half :: Int -> Either String Int
    half n
      | even n = Right (n `div` 2)
      | otherwise = Left (show n ++ " is not even :(")

    shrink :: Int -> Either String Int
    shrink n = do
      a <- half n
      b <- half a
      c <- half b
      half c
    ```

    Стрелка Клейсли `shrink` применяет `half` 4 раза до тех пор, пока не найдет ошибку, что число стало нечетным:

    ```hs
    ghci> shrink 4
    Left "1 is not even :(" -- ошибка возникла на этапе `c <- half b`
    ghci> shrink 16
    Right 1
    ```

*   Для списка монада выглядит так:

    ```hs
    instance Monad [] where
      (>>=) :: [a] -> (a -> [b]) -> [b]
      xs >>= k = concat (map k xs)
    ```

    Оператор связывания принимает стрелку Клейсли `k`, которая применяется для каждого элемента списка `xs` и возвращает список. Получившиеся списки от применения `k` объединяются в один с помощью `concat`

    Это позволяет изменять список на основе значений внутри него:

    ```hs
    ghci> [1, 2, 3] >>= \n -> replicate n n
    [1,2,2,3,3,3]
    ghci> [1, 2] >>= \x -> [10, 20]
    [10,20,10,20]
    ghci> [1, 2] >>= (\x -> [10, 20] >>= \y -> return (x + y))
    [11,21,12,22]
    ```

    Также на основе нотации `do` устроены генераторы списков, поэтому следующие 2 записи эквивалентны:

    ```hs
    example = [(x, y) | x <- [1, 2, 3], y <- [0, 1]]
    -- [(1,0),(1,1),(2,0),(2,1),(3,0),(3,1)]
    
    example' = do
      x <- [1, 2, 3]
      y <- [0, 1]
      return (x, y)
    -- [(1,0),(1,1),(2,0),(2,1),(3,0),(3,1)]
    ```

    Добавление условий добавляет другую строку в запись

    ```hs
    example = [(x, y) | x <- [1, 2, 3], y <- [1, 2], x /= y]
    -- [(1,2),(2,1),(3,1),(3,2)]
    
    example' = do
      x <- [1, 2, 3]
      y <- [1, 2]
      True <- return (x /= y)
      return (x, y)
    -- [(1,2),(2,1),(3,1),(3,2)]
    ```

    Здесь в строке `True <- return (x /= y)` вычисляется значение `x /= y`, которое передается лямбда-функции вида `\True -> ...` - она с помощью сопоставления с образцом выполняется только тогда, когда аргумент равен `True`. Если значение не подходит к образцу, то внутри `do`-нотации вызывается `fail`, который возвращает `[]`

    Запись `True <- return (x /= y)` можно заменить на применение функции `guard (x /= y)` из пакета `Control.Monad`

    Важно помнить, что вычисление над списком затухнет, если на каком-либо этапе получится пустой список `[]` (так как не будет элементов, над которыми применится стрелка Клейсли). Именно такой механизм используется в `True <- return (x /= y)`, поэтому такая запись тоже будет работать:

    ```hs
    example = do
      x <- [1, 2, 3]
      y <- [1, 2]
      -- True <- return (x /= y)
      -- guard (x /= y)
      if x /= y then [245] else []
      return (x, y)
    -- [(1,2),(2,1),(3,1),(3,2)]
    ```

    Значение `245` никак не проявилось в выводе, поэтому не важно, что внутри этого списка (например, можно положить `undefined`). Но, если значения в списке два, то для каждого их этих значений выполняется `return (x, y)`, таким образом элементы дублируются и получается список `[(1,2),(1,2),(2,1),(2,1),(3,1),(3,1),(3,2),(3,2)]`

### Монада `Reader`

Монада `Reader` позволяет выстраивать цепочку вычислений, в которой используется один и тот же контекст (или окружение):

```hs
newtype Reader r a = Reader { runReader :: r -> a }

instance Monad (Reader r) where
  (>>=) :: Reader r a -> (a -> Reader r b) -> Reader r b
  Reader f >>= k = Reader (\r -> runReader (k (f r)) r)
```

Здесь `r` - это тип контекста, а `a` - это запакованное внутри значение

Сама монада доступна в пакете `Control.Monad.Reader`, однако конструктор скрыт, и рекомендуется использовать порождающую функцию `reader`

У монады `Reader` также есть две функции для доступа к контексту:

*   `ask` позволяет получить объект контекста:

    ```hs
    ask :: Reader r r
    ask = reader $ \env -> env
    -- по сути reader id
    ```

*   `asks` позволяет применить функцию к объекту контекста, например, функцию, которая возвращает поле объекта:

    ```hs
    asks :: (r -> a) -> Reader r a
    asks f = reader $ \env -> f env
    -- по сути reader f
    ```

Например, пусть у нас есть объекты типов `Config`, `User` и функции, которые генерируют части HTML-страницы на основе конфигурации и пользователя

```hs
buildPage :: Config -> User -> Html
buildPage cfg user = layout (header cfg) (profile cfg user)

profile :: Config -> User -> Html
profile cfg user = card (avatar cfg user) (badge cfg user)

avatar :: Config -> User -> Html
avatar cfg user = img (cdnUrl cfg <> userAvatar user)
```

Здесь объект типа `Config` используется только в функции `avatar`, чтобы достать ссылку из конфигурации, где лежит аватарка пользователя. Поэтому мы можем использовать `Reader`, хранящий `Config`, тем самым опустив `cfg` в сигнатуре функций:

```hs
import Control.Monad.Reader

type App = Reader Config

--   по сути User -> Reader Config Html
buildPage :: User -> App Html
buildPage user = layout <$> header <*> profile user

profile :: User -> App Html
profile user = card <$> avatar user <*> badge user

avatar :: User -> App Html
avatar user = do
    url <- asks cdnUrl
    pure $ img (url <> userAvatar user)
```

### Монада `Writer`

Монада `Writer` позволяет выполнять цепочку вычислений и накапливать что-то в журнал

```hs
newtype Writer w a = Writer { runWriter :: (a, w) }

instance Monoid w => Monad (Writer w) where
  (>>=) :: Monoid w => Writer w a -> (a -> Writer w b) -> Writer w b
  Writer (a, w1) >>= k =
    let Writer (b, w2) = k a
    in Writer (b, w1 <> w2)
```

Здесь `w` - это тип журнала, а `a` - запакованное значение. Важно, что бы `w` был моноидом, чтобы была возможность объединять журналы с помощью оператора `<>`

Монада `Writer` есть в пакете `Control.Monad.Writer`. Обычно в качестве `w` используется список строк

Для `Writer` есть функции:

*   `tell` для записи в журнал

    ```hs
    tell :: Monoid w => w -> Writer w ()
    tell w = writer ((), w)
    ```

*   `execWriter` для извлечения журнала

    ```hs
    execWriter :: Writer w a -> w
    execWriter = snd . runWriter
    ```

* и другие

Например, пусть есть сервис создания заказов из `validate` и `charge`:

```hs
type Log = [String]

processOrder :: Order -> (Receipt, Log)
processOrder order =
  let (validOrder, log1) = validate order
      (charged,    log2) = charge validOrder
  in (Receipt charged, log1 ++ log2)

validate :: Order -> (Order, Log)
validate order = (order, ["Заказ проверен"])

charge :: Order -> (Int, Log)
charge order = (amount order, ["Списана оплата"])
```

Каждая функция записывает что-то в журнал, но если их станет больше, придется строить цепочку из конкатенации журналов в `processOrder`. Гораздо чище сделать это можно через `Writer`:

```hs
processOrder :: Order -> Writer [String] Receipt
processOrder order = do
  validOrder <- validate order
  charged    <- charge validOrder
  pure (Receipt charged)

validate :: Order -> Writer [String] Order
validate order = do
  tell ["Заказ проверен"]
  pure order

charge :: Order -> Writer [String] Int
charge order = do
  tell ["Списана оплата"]
  pure (amount order)
```

Другой пример - журналирование вычислений:

```hs
import Control.Monad.Writer

calculate :: Int -> Writer [String] Int
calculate x = do
  tell ["Input: " <> show x]
  let y = x * 2
  tell ["multiplied by 2: " <> show y]
  let t = y + 3
  tell ["3 added: " <> show t]
  pure t
```

При использовании вернется журнал операций:

```hs
ghci> runWriter $ calculate 5
(13,["Input: 5","multiplied by 2: 10","3 added: 13"])
ghci> runWriter $ calculate 0
(3,["Input: 0","multiplied by 2: 0","3 added: 3"])
```

### Монада `IO`

Пусть у нас есть консольное приложение:

```hs
module Main where

main :: IO ()
main = do
  putStrLn "What's your name?"
  name <- getLine
  putStrLn ("Hello, " ++ name)
```

Оно использует функции `putStrLn` для вывода в консоль строки и `getLine` для получения ввода. У этих функций такие сигнатуры:

```hs
ghci> :t putStrLn
putStrLn :: String -> IO ()
-- функция из строки, возвращающая монадическое значение IO ()

ghci> :t getLine
getLine :: IO String
-- константа из монады IO String?
```

Так как Haskell использует чистые функции, то проблема заключается в том, что нельзя сделать чистую функцию, делающую чтение и запись куда-то наружу, в данном случае в файловый дескриптор консоли. Например, функция `getChar`, принимающая ничего и возвращающая символ, могла бы выглядеть так:

```hs
getChar :: Char -- константа
```

Но так как Haskell использует ленивые вычисления, нельзя гарантировать, что порядок вызовов `getChar` не изменится, из чего следует неожидаемое поведение. К тому же `getChar` будет иметь постоянное значение

Поэтому нужен какой-либо объект типа `RealWorld`, который представляет из себя внешнее окружение, с помощью которого можно с ним взаимодействовать. Так как объект типа `RealWorld` изменяется, то сигнатура может быть такой:

```hs
getChar :: RealWorld -> (RealWorld, Char)
```

Поэтому приблизительно монада `IO`, которая используется для ввода и вывода, может быть реализована так:

```hs
newtype IO a = IO (RealWorld -> (RealWorld, a))
```

Сам "реальный мир" в [документации Haskell](https://hackage-content.haskell.org/package/ghc-prim-0.13.0/docs/GHC-Prim.html#t:RealWorld) описан так:

> `RealWorld` - это нечто по-настоящему волшебное. Он _примитивен_, но не является _неподнятым_ (отсюда `ptrArg`). Мы никогда не манипулируем значениями типа `RealWorld`; он используется только в системе типов для параметризации `State#`.

В компилятор `IO` определён через тип `State# RealWorld`:

```hs
newtype IO a = IO (State# RealWorld -> (# State# RealWorld, a #))
```

Здесь `State# s` - это примитивная тип-метка состояния, а `RealWorld` - фантомный параметр `s`, который означает, что состояние относится к внешнему миру. Значение этой метки в памяти во время исполнения ничего не содержит, но на этапе компиляции передается от одного действия к другому и, так как следующее действие может получить метку только от предыдущего, а значит, компилятор не может изменить их порядок

Сами функции ввода и вывода внутри вызывают нужные системные вызовы
