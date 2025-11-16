# Задание № 3 Вспомогательный метод

## 1. Исходный код

```csharp
public static class EnumerableExtensions
{public static int FilterAndCount<T>(this IEnumerable<T> items, Func<T, bool> predicate)
    {var filtered = items.Where(predicate).ToList();
        return filtered.Count;
    }}
```

## 2. Анализ недостатков

Предоставленный код имеет ряд недостатков

* Код дублирует логику уже существующего метода Count из LINQ.
* Создание промежуточного списка filtered:
  * Приводит к дополнительному выделению памяти, что может быть неэффективным при больших коллекциях.
  * На создание промежуточного списка также уходит дополнительное время, это снижает производительность без особой причины.
  * Вызов ToList() не нужен, так как метод Count может работать напрямую с IEnumerable.
* В методе нет проверки на null для items и predicate. Хорошей практикой является проверка этих параметров и выброс ArgumentNullException, если они равны null.
* Отсутствует документация
## 3. Улучшенный код

```csharp
/// <summary>
/// Считает кол-во элементов, удовлетворяющих условию
/// </summary>
/// <param name = "items"> Коллекция для фильтрования и счета </param>
/// <param name="predicate"> Функция для фильтрации </param>
/// <returns> Кол-во элементов, удовлетворяющих условию</returns>
/// <exception cref="ArgumentNullException"> Выбрасывается если хотя бы один из аргументов null</exception>
public static class EnumerableExtensions
{
    public static int FilterAndCount<T>(this IEnumerable<T> items, Func<T, bool> predicate)
    {
        ArgumentNullException.ThrowIfNull(items);
        ArgumentNullException.ThrowIfNull(predicate);
        
        return items.Count(predicate);
    }
}
```
Так же хорошим решением будет использование метода Count напрямую, без создания отдельного метода