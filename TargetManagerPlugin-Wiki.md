Добро пожаловать на вики-страницу плагина **TargetManagerPlugin**! Этот плагин для Unreal Engine предоставляет удобный и мощный способ управления объектами (целями) с использованием системы Gameplay Tags. Здесь вы найдете всё необходимое для работы с плагином: инструкции по установке, использованию в Blueprints и C++, а также полный список функций с их описаниями.

---

## Описание

**TargetManagerPlugin** — это инструмент для Unreal Engine, который упрощает управление целями в игровых системах. Он использует Gameplay Tags для классификации и фильтрации объектов, обеспечивая высокую производительность благодаря поддержке параллельной обработки.

### Основные возможности
- **Управление целями**: Добавление и удаление целей с привязкой Gameplay Tags.
- **Быстрый поиск**: Нахождение ближайшей цели с фильтрацией по тегам.
- **Параллельность**: Оптимизация для многопоточной работы.
- **События**: Поддержка хуков до и после операций.
- **Фильтрация**: Методы `HasAny`, `HasAll`, `HasAllExact` для точного выбора.

Плагин подходит для систем ИИ, механик игрока или процедурной генерации.

---

## Установка

1. **Скачивание**:
   - Загрузите плагин с Fab.
   - Поместите папку `TargetManagerPlugin` в директорию `Plugins` вашего проекта.

2. **Активация**:
   - В Unreal Engine откройте **Edit > Plugins**.
   - В разделе **Installed > Gameplay** найдите **TargetManagerPlugin** и включите его.
   - Перезапустите редактор.
---

## Использование в Blueprints

Для работы с плагином в Blueprints выполните следующие шаги:

### Подготовка объекта
- Создайте Blueprint-актор и добавьте интерфейс `TargetInterface`:
  - Откройте **Class Settings**.
  - В разделе **Interfaces** нажмите **Add** и выберите `TargetInterface`.
- Настройте события интерфейса (опционально):
  - `TargetPreAdd`: Перед добавлением цели.
  - `TargetPostAdd`: После добавления.
  - `TargetPreRemove`: Перед удалением.
  - `TargetPostRemove`: После удаления.

### Доступ к подсистеме
- Используйте узел **Get Target Manager Subsystem** из выпадающего меню.

### Примеры
#### Добавление цели
1. Создайте узел **AddTarget**.
2. Подключите:
   - `TargetObject`: Ваш актор.
   - `TagContainer`: Теги (например, "Target.Enemy").
   - `AddedBy`: Кто добавляет (опционально).
3. Выполните узел.

#### Поиск ближайшей цели
1. Создайте узел **FindNearestTargetByTagGroup**.
2. Подключите:
   - `Location`: Вектор позиции (например, позиция игрока).
   - `TagContainer`: Теги для фильтрации.
   - `FilterMethod`: Метод (`HasAny`, `HasAll`, `HasAllExact`).
3. Результат: ближайший объект или `null`.

---

## Использование в C++

Для работы с плагином в C++:

### Реализация интерфейса
- Создайте класс, реализующий `ITargetInterface`:
```cpp
#include "TargetInterface.h"

class AMyTargetActor : public AActor, public ITargetInterface
{
    GENERATED_BODY()
public:
    virtual FVector GetTargetLocation_Implementation() const override { return GetActorLocation(); }
    virtual bool TargetPreAdd_Implementation(UObject* AddedBy, FGameplayTagContainer TagContainer) const override { return true; }
    virtual void TargetPostAdd_Implementation(UObject* TargetObject, FGameplayTagContainer TagContainer) override {}
    virtual void TargetPreRemove_Implementation(UObject* TargetObject, FGameplayTagContainer TagContainer) override {}
    virtual void TargetPostRemove_Implementation(UObject* TargetObject, FGameplayTagContainer TagContainer) override {}
};
```

### Работа с подсистемой
- Получите подсистему:

```cpp
UTargetManagerSubsystem* TargetManager = GetWorld()->GetSubsystem<UTargetManagerSubsystem>();
```

**Пример: Добавление цели**
```cpp
FGameplayTagContainer Tags;
Tags.AddTag(FGameplayTag::RequestGameplayTag("Target.Enemy"));
FTargetID TargetID = TargetManager->AddTarget(this, Tags);
```

**Пример: Поиск цели**
```cpp
FVector Location = GetActorLocation();
UObject* Nearest = TargetManager->FindNearestTargetByTagGroup(Location, Tags, ETagFilterMethod::HasAny);
if (Nearest)
{
    UE_LOG(LogTemp, Log, TEXT("Найдена цель: %s"), *Nearest->GetName());
}
```
# Список функций плагина TargetManager

## Функция `AddTarget(...)`

\\\cpp
UFUNCTION(BlueprintCallable, Category = "Target Manager|Management")
FTargetID AddTarget(UObject* TargetObject, FGameplayTagContainer TagContainer, UObject* AddedBy = nullptr);
\\\

- **Что делает**  
  Регистрирует новый объект (`TargetObject`) в системе как «цель» и присваивает ему контейнер тегов (`TagContainer`). При необходимости передаётся `AddedBy` — тот, кто «добавил» цель (может пригодиться для логики внутри самого `TargetObject`).

- **Как работает**  
  1. Проверяет валидность `TargetObject`.  
  2. Если объект реализует интерфейс `UTargetInterface`, вызывается метод `TargetPreAdd`, который может отменить добавление.  
  3. Создаёт уникальный идентификатор (`UniqueID`) на основе `TargetObject->GetUniqueID()`.  
  4. Если такой объект уже есть в `TargetMap`, возвращается существующий `FTargetID`.  
  5. Иначе, объект добавляется в карту `TargetMap`.  
  6. Вызывается `TargetPostAdd` при наличии `UTargetInterface`.  
  7. Возвращает `FTargetID`.

- **Параметры**  
  - `UObject* TargetObject` — объект, который мы хотим поместить под управление.  
  - `FGameplayTagContainer TagContainer` — набор тегов.  
  - `UObject* AddedBy` — (необязательно) кто добавил цель.

- **Возвращаемое значение**  
  - `FTargetID` — уникальный идентификатор созданной (или уже существующей) цели.

---

## Функция `RemoveTarget(...)`

\\\cpp
UFUNCTION(BlueprintCallable, Category = "Target Manager|Management")
void RemoveTarget(FTargetID TargetID);
\\\

- **Что делает**  
  Удаляет цель с указанным `TargetID` из менеджера.

- **Как работает**  
  1. Определяет, есть ли в `TargetMap` запись с таким `TargetID`.  
  2. Если нет, выводит предупреждение и ничего не делает.  
  3. Если есть, вызывает `TargetPreRemove` (через `UTargetInterface`) у объекта, если он реализует этот интерфейс.  
  4. Удаляет запись из `TargetMap`.  
  5. Вызывает `TargetPostRemove` (через `UTargetInterface`) у объекта.  

- **Параметры**  
  - `FTargetID TargetID` — идентификатор объекта, который требуется убрать.

- **Возвращаемое значение**  
  - Отсутствует (функция `void`).

---

## Функция `RemoveTargetsByTagGroup(...)`

\\\cpp
UFUNCTION(BlueprintCallable, Category = "Target Manager|Management")
void RemoveTargetsByTagGroup(FGameplayTagContainer TagContainer, ETagFilterMethod FilterMethod = ETagFilterMethod::HasAny);
\\\

- **Что делает**  
  Удаляет все объекты, чьи теги удовлетворяют заданному набору тегов (с учётом метода фильтрации).

- **Как работает**  
  1. Итерация по всей `TargetMap`.  
  2. Для каждого `TargetInfo` проверяется, удовлетворяют ли теги `TagContainer` условиям `FilterMethod`:  
     - `HasAny` — объект имеет хотя бы один тег из `TagContainer`.  
     - `HasAll` — объект имеет все теги из `TagContainer`.  
     - `HasAllExact` — объект имеет ровно тот же набор тегов (без лишних).  
  3. Если условие выполняется, вызывается `TargetPreRemove` (через интерфейс, если есть).  
  4. Удаление всех подходящих ключей (`KeysToRemove`) из `TargetMap`.  
  5. После удаления вызывается `TargetPostRemove`.  

- **Параметры**  
  - `FGameplayTagContainer TagContainer` — набор тегов для фильтрации.  
  - `ETagFilterMethod FilterMethod` — метод проверки тегов (по умолчанию `HasAny`).

- **Возвращаемое значение**  
  - Отсутствует (функция `void`).

---

## Функция `ParallelRemoveTargetsByTagGroup(...)`

\\\cpp
UFUNCTION(BlueprintCallable, Category = "Target Manager|Management")
void ParallelRemoveTargetsByTagGroup(FGameplayTagContainer TagContainer, ETagFilterMethod FilterMethod = ETagFilterMethod::HasAny);
\\\

- **Что делает**  
  То же самое, что и `RemoveTargetsByTagGroup`, но операция частично параллелится, что может ускорить процесс при большом числе целей.

- **Как работает**  
  1. Сначала мы собираем список всех ключей, удовлетворяющих условиям фильтра. При этом вызываем `TargetPreRemove` по мере нахождения таких целей.  
  2. Затем с помощью `ParallelFor` удаляем все эти ключи, вызывая `TargetPostRemove`.  
  3. Параллельное удаление может дать выигрыш в производительности, когда объектов много и проверка фильтра достаточно ресурсоёмка.  

- **Параметры**  
  - `FGameplayTagContainer TagContainer` — теги для фильтрации.  
  - `ETagFilterMethod FilterMethod` — метод проверки.  

- **Возвращаемое значение**  
  - Отсутствует (функция `void`).

---

## Функция `FindNearestTargetByTagGroup(...)`

\\\cpp
UFUNCTION(BlueprintCallable, Category = "Target Manager|Query")
UObject* FindNearestTargetByTagGroup(FVector Location, FGameplayTagContainer TagContainer, ETagFilterMethod FilterMethod = ETagFilterMethod::HasAny);
\\\

- **Что делает**  
  Ищет ближайший объект, который удовлетворяет набору тегов (с учётом `FilterMethod`).

- **Как работает**  
  1. Итерация по `TargetMap`.  
  2. Для каждого `TargetInfo` проверяет соответствие тегов.  
  3. Если объект реализует `UTargetInterface`, у него вызывается `GetTargetLocation(...)`.  
  4. Сравнивается дистанция между `Location` и позицией найденной цели.  
  5. Сохраняется объект с минимальной дистанцией.  
  6. Если ничего не найдено, выводится предупреждение в лог.  
  7. Возвращает самую близкую цель или `nullptr`, если нет подходящих.  

- **Параметры**  
  - `FVector Location` — точка, от которой идёт поиск ближайшей цели.  
  - `FGameplayTagContainer TagContainer` — набор тегов для фильтрации.  
  - `ETagFilterMethod FilterMethod` — метод проверки тегов.  

- **Возвращаемое значение**  
  - `UObject*` — ближайший валидный объект-цель или `nullptr`, если ничего не найдено.

---

## Функция `ParallelFindNearestTargetByTagGroup(...)`

\\\cpp
UFUNCTION(BlueprintCallable, Category = "Target Manager|Query")
UObject* ParallelFindNearestTargetByTagGroup(FVector Location, FGameplayTagContainer TagContainer, ETagFilterMethod FilterMethod = ETagFilterMethod::HasAny);
\\\

- **Что делает**  
  Аналогично `FindNearestTargetByTagGroup`, но поиск разделяется на несколько задач (Chunk'и), которые обрабатываются параллельно, чтобы ускорить поиск среди большого количества целей.

- **Как работает**  
  1. Собирается массив всех пар (Key, FTargetInfo) из `TargetMap`.  
  2. Делится этот массив на куски (количество кусков примерно равно количеству доступных ядер — 1).  
  3. Каждый кусок обрабатывается в параллельном потоке: внутри каждого ищется ближайшая цель для данного куска.  
  4. Собираются результаты всех потоков, и выбирается та, у которой минимальная дистанция.  
  5. Возвращается ближайшая цель или `nullptr`, если ничего не найдено.  

- **Параметры**  
  - `FVector Location` — точка, от которой меряется расстояние.  
  - `FGameplayTagContainer TagContainer` — набор тегов для фильтрации.  
  - `ETagFilterMethod FilterMethod` — метод проверки (по умолчанию `HasAny`).  

- **Возвращаемое значение**  
  - `UObject*` — ближайший объект-цель или `nullptr`, если подходящих нет.

---

## Итоги
**UTargetManagerSubsystem** — это мощная сабсистема для управления объектами-целями в Unreal Engine. Она гибкая и позволяет:
- Легко **добавлять** и **удалять** цели.
- Искать ближайшие объекты по заданным тегам.
- Выполнять часть операций **параллельно**, что особенно круто при большом количестве целей.

Если твой проект использует теги GameplayTags и у тебя есть объекты, которые нужно часто фильтровать и искать (например, NPC, Collectibles, враги, союзники, etc.), то эта сабсистема отлично встраивается в игровой процесс и улучшает производительность благодаря параллельным операциям.
``` 