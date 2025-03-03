# Welcome to TargetManagerPlugin

Welcome to the **TargetManagerPlugin** wiki page! This plugin for Unreal Engine provides a convenient and powerful way to manage objects (targets) using the Gameplay Tags system. Here you will find everything you need to work with the plugin: installation instructions, usage examples in Blueprints and C++, as well as a complete list of functions and their descriptions.

---

## Description

**TargetManagerPlugin** is a tool for Unreal Engine that simplifies the management of targets in game systems. It uses Gameplay Tags to classify and filter objects, ensuring high performance thanks to parallel processing support.

### Key Features
- **Target Management**: Add and remove targets linked to Gameplay Tags.
- **Fast Search**: Find the nearest target with tag filtering (including parallel search).
- **Parallelism**: Optimized for multithreaded operations.
- **Events**: Hook into the before/after operations (add/remove).
- **Filtering**: Use `HasAny`, `HasAll`, and `HasAllExact` methods for precise selection.

The plugin is well-suited for AI systems, player mechanics, or procedural generation.

---

## Installation

1. **Download**:
   - Download the plugin from Fab.
   - Place the `TargetManagerPlugin` folder in your project's `Plugins` directory.

2. **Activation**:
   - In Unreal Engine, go to **Edit > Plugins**.
   - Under **PROJECT > Gameplay**, find **TargetManagerPlugin** and enable it.
   - Restart the editor.

---

## Using in Blueprints

To use this plugin in Blueprints, follow these steps:

### Preparing the Object
- Create a Blueprint Actor and add the `TargetInterface` interface:
  - Open **Class Settings**.
  - In the **Interfaces** section, click **Add** and select `TargetInterface`.
- Set up interface events (optional):
  - `TargetPreAdd`: Called before adding a target.
  - `TargetPostAdd`: Called after adding a target.
  - `TargetPreRemove`: Called before removing a target.
  - `TargetPostRemove`: Called after removing a target.

### Accessing the Subsystem
- Use the **Get Target Manager Subsystem** node from the dropdown menu.

### Examples
#### Adding a Target
1. Create the **AddTarget** node.
2. Plug in:
   - `TargetObject`: Your actor.
   - `TagContainer`: Tags (for example, "Target.Enemy").
   - `AddedBy`: The object responsible for adding (optional).
3. Execute the node.

#### Finding the Nearest Target
1. Create the **FindNearestTargetByTagGroup** node.
2. Plug in:
   - `Location`: A vector position (for example, the player’s position).
   - `TagContainer`: Tags for filtering.
   - `FilterMethod`: The method (`HasAny`, `HasAll`, or `HasAllExact`).
3. The result is the nearest object or `null`.

---

## TargetInterface

**ITargetInterface** is an interface that any object (Actor or `UObject`) must implement to be recognized as a “target” by `TargetManagerSubsystem`. It provides methods for add/remove events as well as a key function to get the target’s location in the game world — `FVector GetTargetLocation() const;`

### Interface Signature

```cpp
UINTERFACE(MinimalAPI)
class UTargetInterface : public UInterface
{
    GENERATED_BODY()
};

class TARGETMANAGERPLUGIN_API ITargetInterface
{
    GENERATED_BODY()

public:
    // Returns the current position of the target (used when searching for the nearest target).
    UFUNCTION(BlueprintCallable, BlueprintNativeEvent, Category = "Target Manager")
    FVector GetTargetLocation() const;
    virtual FVector GetTargetLocation_Implementation() const { return FVector::ZeroVector; }

    /**
     * Called before adding the target to the manager.
     * @param AddedBy The object initiating the addition.
     * @param TagContainer The set of Gameplay Tags associated with the target.
     * @return True by default to allow adding the target, false to cancel. In Blueprint, ensure to set Return Value to true if addition is allowed.
     */
    UFUNCTION(BlueprintCallable, BlueprintNativeEvent, Category = "Target Manager|Events")
    bool TargetPreAdd(UObject* AddedBy, FGameplayTagContainer TagContainer) const;
    virtual bool TargetPreAdd_Implementation(UObject* AddedBy, FGameplayTagContainer TagContainer) const { return true; }

    UFUNCTION(BlueprintCallable, BlueprintNativeEvent, Category = "Target Manager|Events")
    void TargetPostAdd(UObject* TargetObject, FGameplayTagContainer TagContainer);
    virtual void TargetPostAdd_Implementation(UObject* TargetObject, FGameplayTagContainer TagContainer) {}

    UFUNCTION(BlueprintCallable, BlueprintNativeEvent, Category = "Target Manager|Events")
    void TargetPreRemove(UObject* TargetObject, FGameplayTagContainer TagContainer);
    virtual void TargetPreRemove_Implementation(UObject* TargetObject, FGameplayTagContainer TagContainer) {}

    UFUNCTION(BlueprintCallable, BlueprintNativeEvent, Category = "Target Manager|Events")
    void TargetPostRemove(UObject* TargetObject, FGameplayTagContainer TagContainer);
    virtual void TargetPostRemove_Implementation(UObject* TargetObject, FGameplayTagContainer TagContainer) {}
};


#### Описание ключевых методов

- **FVector GetTargetLocation() const**  
  Allows **TargetManagerSubsystem** to get the object’s coordinates for correctly determining the nearest target.  
  By default, it returns `FVector::ZeroVector`, so in your actor (or `UObject`), it’s best to override and return the actual position:
  ```cpp
  virtual FVector GetTargetLocation_Implementation() const override
  {
      return GetActorLocation();
  }
  ```

- **bool TargetPreAdd(...)**  
  Called before adding the object to the manager. Returning false cancels the addition.

- **void TargetPostAdd(...)**  
  Triggered immediately after the object is added. You can add notification or initialization logic here.

- **void TargetPreRemove(...)**  
  Called before the object is removed. Useful for freeing resources or stopping AI.

- **void TargetPostRemove(...)**  
  Called after the object is removed. Handy for post-processing (e.g., notifications).

---

## Using in C++

To work with the plugin in C++:

### Implementing the Interface
- Create a class that implements `ITargetInterface`:

```cpp
#include "TargetInterface.h"

class AMyTargetActor : public AActor, public ITargetInterface
{
    GENERATED_BODY()
public:
    virtual FVector GetTargetLocation_Implementation() const override
    {
        return GetActorLocation();
    }

    virtual bool TargetPreAdd_Implementation(UObject* AddedBy, FGameplayTagContainer TagContainer) const override
    {
        // For example, always allow addition
        return true;
    }

    virtual void TargetPostAdd_Implementation(UObject* TargetObject, FGameplayTagContainer TagContainer) override
    {
        // Logic after adding the target
    }

    virtual void TargetPreRemove_Implementation(UObject* TargetObject, FGameplayTagContainer TagContainer) override
    {
        // Actions before removal
    }

    virtual void TargetPostRemove_Implementation(UObject* TargetObject, FGameplayTagContainer TagContainer) override
    {
        // Actions after removal
    }
};
```

### Working with the Subsystem
- Obtain the subsystem:

```cpp
UTargetManagerSubsystem* TargetManager = GetWorld()->GetSubsystem<UTargetManagerSubsystem>();
```

**Example: Adding a Target**

```cpp
FGameplayTagContainer Tags;
Tags.AddTag(FGameplayTag::RequestGameplayTag("Target.Enemy"));

FTargetID TargetID = TargetManager->AddTarget(this, Tags);
```

**Example: Finding the Nearest Target**

```cpp
FVector Location = GetActorLocation();
UObject* Nearest = TargetManager->FindNearestTargetByTagGroup(Location, Tags, ETagFilterMethod::HasAny);
if (Nearest)
{
    UE_LOG(LogTemp, Log, TEXT("Found target: %s"), *Nearest->GetName());
}
```

---

# TargetManager Plugin Function List

## Function `AddTarget(...)`

```cpp
UFUNCTION(BlueprintCallable, Category = "Target Manager|Management")
FTargetID AddTarget(UObject* TargetObject, FGameplayTagContainer TagContainer, UObject* AddedBy = nullptr);
```

- **What It Does**  
  Registers a new object  (`TargetObject`) in the system as a “target” and assigns it a tag container (`TagContainer`). Optionally, `AddedBy` can be provided — the one who “added” the target (which can be useful for logic within the `TargetObject`itself)..

- **How It Works**  
  1. Checks the validity of `TargetObject`.  
  2. If the object implements `ITargetInterface`, the `TargetPreAdd` method is called, which can cancel the addition.  
  3. Creates a unique identifier (`UniqueID`) based on `TargetObject->GetUniqueID()`.  
  4. If such an object already exists in `TargetMap`, the existing `FTargetID` is returned.  
  5. Otherwise, the object is added to `TargetMap`.  
  6. Calls `TargetPostAdd` if the object implements `ITargetInterface`.  
  7. Returns `FTargetID`.

- **Parameters**  
  - `UObject* TargetObject` — the object you want to place under management.  
  - `FGameplayTagContainer TagContainer` — the set of tags.  
  - `UObject* AddedBy` — (optional) the entity that added the target.

- **Return Value**  
  - `FTargetID` — the unique identifier of the newly created (or already existing) target.

---

## `RemoveTarget(...)` Function


```cpp
UFUNCTION(BlueprintCallable, Category = "Target Manager|Management")
void RemoveTarget(FTargetID TargetID);
```

- **What It Does**  
  Removes the target with the specified `TargetID` from the manager.

- **How It Works**  
  1. Determines whether `TargetMap` contains an entry with that `TargetID`.  
  2. If not found, logs a warning and does nothing.  
  3. If found, calls `TargetPreRemove` (through `ITargetInterface`) on the object, if the object implements it.  
  4. Removes the entry from `TargetMap`.  
  5. Calls `TargetPostRemove` (through `ITargetInterface`) on the object.

- **Parameters**  
  - `FTargetID TargetID` — the identifier of the object to be removed.

- **Return Value**  
  - None (function returns `void`).

---

## `RemoveTargetsByTagGroup(...)` Function

```cpp
UFUNCTION(BlueprintCallable, Category = "Target Manager|Management")
void RemoveTargetsByTagGroup(FGameplayTagContainer TagContainer, ETagFilterMethod FilterMethod = ETagFilterMethod::HasAny);
```

- **What It Does**  
  Removes all objects whose tags satisfy the specified set of tags (taking the filtering method into account).

- **How It Works**  
  1. Iterates through the entire `TargetMap`.  
  2. For each `TargetInfo`, checks whether its tags in `TagContainer` meet the `FilterMethod` criteria:  
     - `HasAny` — the object has at least one tag from `TagContainer`.  
     - `HasAll` — the object has all tags from `TagContainer`.  
     - `HasAllExact` — the object has exactly the same set of tags (no extras).  
  3. If the condition is met, calls `TargetPreRemove` (through the interface, if present).  
  4. Removes all matching keys (`KeysToRemove`) from `TargetMap`.  
  5. After removal, calls `TargetPostRemove`.

- **Parameters**  
  - `FGameplayTagContainer TagContainer` — the set of tags for filtering.  
  - `ETagFilterMethod FilterMethod` — the tag checking method (defaults to `HasAny`).

- **Return Value**  
  - None (the function returns `void`).

---

## `ParallelRemoveTargetsByTagGroup(...)` Function

```cpp
UFUNCTION(BlueprintCallable, Category = "Target Manager|Management")
void ParallelRemoveTargetsByTagGroup(FGameplayTagContainer TagContainer, ETagFilterMethod FilterMethod = ETagFilterMethod::HasAny);
```

- **What It Does**  
  Performs the same action as `RemoveTargetsByTagGroup`, but partially parallelizes the operation, which can speed things up when dealing with a large number of targets.

- **How It Works**  
  1. First, a list of all keys that match the filter criteria is collected. During this process, `TargetPreRemove` is called for each target found.  
  2. Then, `ParallelFor` is used to remove all those keys, calling `TargetPostRemove` in the process.  
  3. Parallel removal can provide a performance boost when there are many objects and checking the filter is resource-intensive.

- **Parameters**  
  - `FGameplayTagContainer TagContainer` — the tags used for filtering.  
  - `ETagFilterMethod FilterMethod` — the method of tag checking.

- **Return Value**  
  - None (the function returns `void`).

---

## `FindNearestTargetByTagGroup(...)` Function

```cpp
UFUNCTION(BlueprintCallable, Category = "Target Manager|Query")
UObject* FindNearestTargetByTagGroup(FVector Location, FGameplayTagContainer TagContainer, ETagFilterMethod FilterMethod = ETagFilterMethod::HasAny);
```

- **What It Does**  
  Searches for the nearest object that meets the specified set of tags (according to `FilterMethod`).

- **How It Works**  
  1. Iterates through `TargetMap`.  
  2. For each `TargetInfo`, checks the tags for a match.  
  3. If the object implements `ITargetInterface`, `GetTargetLocation(...)` is called on it.  
  4. Compares the distance between `Location` and the position of the found target.  
  5. Keeps track of the object with the smallest distance.  
  6. If no match is found, logs a warning.  
  7. Returns the closest target or `nullptr` if none match.

- **Parameters**  
  - `FVector Location` — the point from which to search for the nearest target.  
  - `FGameplayTagContainer TagContainer` — the set of tags used for filtering.  
  - `ETagFilterMethod FilterMethod` — the method for tag checking.

- **Return Value**  
  - `UObject*` — the nearest valid target or `nullptr` if none is found.

---

## `ParallelFindNearestTargetByTagGroup(...)` Function

```cpp
UFUNCTION(BlueprintCallable, Category = "Target Manager|Query")
UObject* ParallelFindNearestTargetByTagGroup(FVector Location, FGameplayTagContainer TagContainer, ETagFilterMethod FilterMethod = ETagFilterMethod::HasAny);
```

- **What It Does**  
  Similar to `FindNearestTargetByTagGroup`, but the search is split into several tasks (chunks) that run in parallel, speeding up the process when you have a large number of targets.

- **How It Works**  
  1. Collects an array of all (Key, FTargetInfo) pairs from `TargetMap`.  
  2. Splits this array into chunks (the number of chunks is roughly equal to the number of available cores minus one).  
  3. Each chunk is processed in a parallel thread: the nearest target for that chunk is found.  
  4. The results from all threads are then combined, and the one with the smallest distance is chosen.  
  5. Returns the nearest target or `nullptr` if none are found.

- **Parameters**  
  - `FVector Location` — the point from which distance is measured.  
  - `FGameplayTagContainer TagContainer` — the set of tags for filtering.  
  - `ETagFilterMethod FilterMethod` — the checking method (defaults to `HasAny`).

- **Return Value**  
  - `UObject*` — the nearest target object or `nullptr` if no suitable targets are found.

---

## Summary

**UTargetManagerSubsystem** is a powerful subsystem for managing target objects in Unreal Engine. It’s flexible and allows you to:
- Easily **add** and **remove** targets
- Find the nearest objects by their assigned tags
- Perform part of the operations **in parallel**, which is especially helpful when dealing with a large number of targets

If your project uses GameplayTags and you have objects that need frequent filtering and searching (e.g., NPCs, Collectibles, enemies, allies, etc.), this subsystem integrates nicely into your gameplay and boosts performance thanks to its parallel operations.
