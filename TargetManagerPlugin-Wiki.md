# TargetManagerPlugin Wiki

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
   - Загрузите плагин с [GitHub](https://github.com/your-repo/TargetManagerPlugin) или Fab.
   - Поместите папку `TargetManagerPlugin` в директорию `Plugins` вашего проекта.

2. **Активация**:
   - В Unreal Engine откройте **Edit > Plugins**.
   - В разделе **Installed > Gameplay** найдите **TargetManagerPlugin** и включите его.
   - Перезапустите редактор.

3. **Зависимости**:
   - Убедитесь, что модуль `GameplayTags` добавлен в ваш проект.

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
- Используйте узел **Get World Subsystem**.
- Выберите `TargetManagerSubsystem` из выпадающего меню.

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

### Подключение модуля
- В файле `.Build.cs` добавьте:
```csharp
PublicDependencyModuleNames.AddRange(new string[] { "TargetManagerPlugin" });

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


