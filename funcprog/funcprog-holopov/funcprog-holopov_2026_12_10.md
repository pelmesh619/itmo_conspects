## Лекция 8. Классы типов `Alternative`, `MonadFail` и `MonadError`

### `Alternative`

`Alternative` - это класс типов в Haskell, который описывает вычисления с возможностью выбора между несколькими вариантами. `Alternative` полезен, когда вычисление может иметь несколько результатов или завершиться неудачей

Класс `Alternative` определен в `Control.Applicative` так:

```hs
ghci> :i Alternative            
type Alternative :: (* -> *) -> Constraint
class Applicative f => Alternative f where
  empty :: f a
  (<|>) :: f a -> f a -> f a
  some :: f a -> f [a]
  many :: f a -> f [a]
  {-# MINIMAL empty, (<|>) #-}
        -- Defined in `GHC.Internal.Base'
-- ...
```

Как можно заметить, `Alternative` требует, чтобы вложенный тип был аппликативным функтором. Для определения `Alternative` нужно определить две функции:

* `empty` возвращает пустое вычисление, которое не содержит результата, например, для `Alternative Maybe` значение `empty` равно `Nothing`

* `<|>` - оператор альтернативы, выбирающий между двумя вычислениями. Логически

Для `Alternative` справедливы законы:

* Ассоциативность - `(a <|> b) <|> c = a <|> (b <|> c)`
* Существование нейтрального элемента - `empty <|> x = x = x <|> empty`

Как можно догадаться, `Alternative` представляет собой моноид над аппликативными функторами

Рассмотрим реализацию `Alternative` для основных типов:

*   `Maybe a`:

    ```hs
    instance Alternative Maybe where
      empty :: Maybe a
      empty = Nothing

      (<|>) :: Maybe a -> Maybe a -> Maybe a
      Nothing <|> right = right
      left    <|> _     = left
    ```

    Для `Maybe a` неудачным считается результат `Nothing`, а в цепочке `<|>` возвращается первый `Just`, например:

    ```hs
    ghci> Nothing <|> Just 42
    Just 42
    ghci> Just 69 <|> Just 42
    Just 69
    ghci> Just 69 <|> Nothing
    Just 69
    ```

*   `[a]`:

    ```hs
    instance Alternative [] where
      empty :: [a]
      empty = []

      (<|>) :: [a] -> [a] -> [a]
      (<|>) = (++)
    ```

    Для списков пустое значение - это `[]`, а результат объединения - это конкатенация

Для `Either e a` и `(->) r` в стандартной библиотеке нет реализации, так как:

* Для `Either e` отсутствием варианта `empty` можно считать нейтральный элемент `Left mempty`, если `e` реализует моноид, но не всегда нейтральный элемент моноида отражает отсутствие варианта
* Для `(->) r` функции `empty` и `<|>` не имеют смысла, так как их значения зависят исключительно от возвращаемого значения

На основе `empty` и `<|>` класс типов `Alternative` реализует еще две функции:

```hs
class Applicative f => Alternative f where
  some :: f a -> f [a]
  some v = (:) <$> v <*> many v

  many :: f a -> f [a]
  many v = some v <|> pure []
```

* `some` повторяет вычисление один или более раз - если первый запуск провалится (то есть вернул `empty`), то вернется `empty`
* `many` - ноль или более раз (0+). Если с самого начала провал, вернёт пустой список `pure []`

Для `Just` и непустых списков функции `some` и `many` входят в бесконечную рекурсию. Но `some` и `many` полезны для обработки последовательностей (в том числе в парсинге). Пусть есть тип `Step`, хранящий функцию, которая возвращает `Nothing` или `Just` в зависимости от элемента списка:

```hs
newtype Step s a = Step { runStep :: s -> Maybe (a, s) }

instance Functor (Step s) where
  fmap f (Step g) = Step $ \s -> (\(a, s') -> (f a, s')) <$> g s

instance Applicative (Step s) where
  pure x = Step $ \s -> Just (x, s)
  Step ff <*> Step fa = Step $ \s -> do
    (f, s1) <- ff s
    (a, s2) <- fa s1
    pure (f a, s2)

instance Alternative (Step s) where
  empty = Step $ \_ -> Nothing
  Step p1 <|> Step p2 = Step $ \s -> p1 s <|> p2 s
```

Для функции, которая возвращает `Just`, если элемент четный:

```hs
popIfEven :: Step [Int] Int
popIfEven = Step $ \xs -> case xs of
  (y:ys) -> if y `mod` 2 == 0 then Just (y, ys) else Nothing
  []     -> Nothing
```

`some` и `many` извлекут первые четные элементы из списка:

```hs
ghci> runStep (some popIfEven) ([] :: [Int])
Nothing
ghci> runStep (many popIfEven) ([] :: [Int])
Just ([],[])
ghci> runStep (some popIfEven) [10, 5, 2]
Just ([10],[5,2])
ghci> runStep (many popIfEven) [10, 5, 2]
Just ([10],[5,2])
```

### `MonadFail`

`MonadFail` - это класс типов, который описывает поведение при неудачном сопоставлении с образцом внутри do-нотации. `MonadFail` определен в модуле `Control.Monad.Fail`:

```hs
class Monad m => MonadFail m where
    fail :: String -> m a
```

Метод `fail` принимает строку с описанием ошибки и возвращает вычисление, представляющее неудачу

Рассмотрим пример ранее:

```hs
example' = do
  x <- [1, 2, 3]
  y <- [1, 2]
  True <- return (x /= y)
  return (x, y)
```

Здесь элементы списков `x` и `y` сравниваются на равенство с помощью сопоставления с `True`. Внутри компилятора выражение превращает в подобное этому:

```hs
example' :: [(Int, Int)]
example' =
  [1, 2, 3] >>= \x ->
    [1, 2] >>= \y ->
      return (x /= y) >>= \b ->
        case b of
          True -> return (x, y)
          _    -> fail "some fail text"
```

Если же значение `b = (x /= y)` не равно `True`, то есть для нет шаблона, то возвращается результат `fail`, который для `MonadFail []` равен `[]`

---

До версии компилятора GHC 8.0 функция `fail` была членом класса типов `Monad`, но после 8.8.1 была выделена в отдельный класс `MonadFail`

Рассмотрим реализацию `MonadFail` для основных классов типов:

*   Для `Maybe a` результат `fail` - это `Nothing`

    ```hs
    instance MonadFail Maybe where
      fail _ = Nothing
    ```

*   Для `[a]` результат `fail` - это пустой список

    ```hs
    instance MonadFail [a] where
      fail _ = []
    ```

Для `Either e a` нет представителя `MonadFail`, так как `fail` принимает `String`, но в `Either e` тип `e` для `Left e` может быть любым типом, а для `(->) r` нельзя провести сопоставление с образцом, так как функции нельзя проверять на равенство

### `MonadError`

`MonadError` - это класс типов, предназначенный для обработки ошибок внутри монадических вычислений. `MonadError` позволяет генерировать, перехватывать ошибки и восстанавливать выполнение после ошибки и определен в модуле `Control.Monad.Error.Class`:

```hs
ghci> :i MonadError                   
type MonadError :: * -> (* -> *) -> Constraint
class Monad m => MonadError e m | m -> e where
  throwError :: e -> m a
  catchError :: m a -> (e -> m a) -> m a
  {-# MINIMAL throwError, catchError #-}
        -- Defined in `Control.Monad.Error.Class'
-- ...
```

Здесь `e` - это тип ошибки, а `m` - тип монады, причем тип `e` зависит от типа `m` (то есть у одной монады `m` может быть только один тип ошибки `e`)

Функции `MonadError`:

* `throwError` создает ошибку
* `catchError` перехватывает ошибку и позволяет обработать ее с помощью функции `(e -> m a)`

Рассмотрим реализацию `MonadError` для основных классов типов:

*   Для `Either e`:

    ```hs
    instance MonadError e (Either e) where
      throwError :: e -> Either e a
      throwError err = Left err

      catchError :: Either e a -> (e -> Either e a) -> Either e a
      catchError (Left e)  h = h e
      catchError (Right x) _ = Right x
    ```

    Для `Either` ошибкой будем считать `Left e`, а для обработки используется сопоставлением с шаблоном. Например:

    ```hs
    divide :: Int -> Int -> Either String Int
    divide _ 0 = throwError "деление на ноль"
    divide x y = return (x `div` y)

    safe :: Either String Int
    safe =
      (Right 8 >>= \x -> divide x 0)
        `catchError` \_ -> return 0
    ```

    Здесь `safe` вернет `Right 0`

*   Для `Maybe`:

    ```hs
    instance MonadError () Maybe where
      throwError :: () -> Maybe a
      throwError () = Nothing

      catchError :: Maybe a -> (() -> Maybe a) -> Maybe a
      catchError Nothing  h = h ()
      catchError (Just x) _ = Just x
    ```

    Аналогично `Either` здесь ошибкой считается `Nothing`. Так как в `Nothing` нельзя ничего положить, в качестве аргумента для `throwError` принимаем `()`

    Например, так можно сделать функцию, делящую число пополам:

    ```hs
    half :: Int -> Maybe Int
    half n
      | even n = Just (n `div` 2)
      | otherwise = throwError ()
    ```

    Пример использования:

    ```hs
    ghci> half 8 `catchError` \_ -> Just (-1)
    Just 4
    ghci> half 7 `catchError` \_ -> Just (-1)
    Just (-1)
    ```

## Extra

Дополнительные материалы для изучения функционального программирования и языка Haskell:

* Плейлист лекций по функциональному программированию Москвина Д. Н. - [\*тык\*](https://www.youtube.com/playlist?list=PLlb7e2G7aSpTDub2LFDVBvvjWj-53Gfuh)
* Классы типов `Foldable` ([\*тык\*](https://hackage-content.haskell.org/package/base-4.22.1.0/docs/Data-Foldable.html#t:Foldable)) и `Traversable` ([\*тык\*](https://hackage-content.haskell.org/package/base-4.22.1.0/docs/Data-Traversable.html#t:Traversable))
* Статьи про теорию категорий - [\*тык\*](https://gist.github.com/maestrow/a640be2767f6553f4664ff1ce4043dfd)
* Видео про слабую головную нормальную форму (WHNF) - [\*тык\*](https://www.youtube.com/watch?v=RlT4IRxkuus)
* Прагмы в Haskell - [\*тык\*](https://downloads.haskell.org/~ghc/7.0.3/docs/html/users_guide/pragmas.html)
* Многопоточность в Haskell - [\*тык\*](https://hackage-content.haskell.org/package/base-4.22.1.0/docs/Control-Concurrent.html)
* Ленивые вычисления - [\*тык\*](https://wiki.haskell.org/Lazy_evaluation), отложенные вычисления - [\*тык\*](https://wiki.haskell.org/Thunk)
* Класс типов `Comonad` - [\*тык\*](https://hackage-content.haskell.org/package/comonad-5.0.10/docs/Control-Comonad.html)
* Фреймворки:
    * Hedgehog для написания тестов, основанных на свойствах, - [\*тык\*](https://hackage.haskell.org/package/hedgehog-0.6/docs/Hedgehog.html)
    * Пакет containers, содержащий основные структуры данных, - [\*тык\*](https://hackage.haskell.org/package/containers)
    * Megaparsec ([\*тык\*](https://hackage.haskell.org/package/megaparsec)) и Parsec ([\*тык\*](https://hackage.haskell.org/package/parsec)) для создания парсеров
    * Lens для императивного программирования - [\*тык\*](https://hackage.haskell.org/package/lens), статья с примерами - [\*тык\*](https://habr.com/ru/articles/190442/)
    * Servant ([\*тык\*](https://hackage.haskell.org/package/servant)) и Yesod ([\*тык\*](https://www.yesodweb.com/)) для создания бэкенда
* Игровая разработка на Haskell - [\*тык\*](https://haskell-game.dev/)
