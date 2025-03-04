# Welcome to ObjectTrackerPlugin

Welcome to the **ObjectTrackerPlugin** wiki page! This Unreal Engine plugin provides a quick and convenient way to track and query `UObject` instances using Gameplay Tags. Here, you’ll find everything you need to get started, from installation and Blueprint/C++ usage examples to a complete list of functions with their descriptions.

---

## Description

**ObjectTrackerPlugin** is a high-performance solution designed to simplify managing `UObject` instances in your Unreal Engine projects. By leveraging Gameplay Tags for filtering and a fast ID-based lookup system (using `uint32`), it outperforms traditional approaches like `GetAllActorsOfClass`, reducing CPU overhead. Its parallel-processing capabilities are particularly beneficial in large-scale projects that require efficient handling of numerous objects—for example, AI systems, gameplay mechanics, or any scenario needing flexible object tracking.

### Key Features

- **Object Tracking**: Add, remove, and manage `UObject` instances with Gameplay Tags.  
- **Fast Lookups**: Access objects directly by their unique `uint32` ID.  
- **Advanced Queries**: Search for objects by tags, find the nearest object by position, or retrieve lists of all tracked objects and their IDs.  
- **Parallel Operations**: Perform operations in multiple threads for improved performance when dealing with large numbers of objects.  
- **Events**: Hook into pre- and post-add/remove events via `ObjectTrackerInterface`.  
- **Filtering**: Use `HasAny`, `HasAll`, or `HasAllExact` to filter by tags.  
- **Maintenance**: Clean up invalid objects and maintain your tracked objects efficiently.

If you plan to manage large numbers of objects (AI, character mechanics, procedural systems, etc.), this plugin can be a powerful ally to keep performance high.

---

## Installation

1. **Download**:
   - Download the plugin from Fab (or another source).
   - Place the `ObjectTrackerPlugin` folder into your project’s `Plugins` directory.

2. **Activation**:
   - In Unreal Engine, go to **Edit > Plugins**.
   - Under **PROJECT > Gameplay**, find **ObjectTrackerPlugin** and enable it.
   - Restart the editor.

---

## Using in Blueprints

To use the plugin in Blueprints, follow these steps:

### Preparing the Object

1. Create a Blueprint Actor or `UObject` to which you will add the `ObjectTrackerInterface`:
   - Open **Class Settings**.
   - In the **Interfaces** section, click **Add** and select `ObjectTrackerInterface`.

2. (Optional) Implement the interface events:
   - `ObjectPreAdd`: Called before the object is added to the tracker.
   - `ObjectPostAdd`: Called immediately after the object is added.
   - `ObjectPreRemove`: Called before the object is removed.
   - `ObjectPostRemove`: Called after the object is removed.

3. (Required for nearest-object searches) Override the `GetObjectLocation` function to return your object’s coordinates (for example, `GetActorLocation` if it’s an Actor).

### Accessing the Subsystem

- Use the **Get Object Tracker Subsystem** node in Blueprints to obtain a reference to the `UObjectTrackerSubsystem`.

### Examples

#### Adding an Object
1. Create the **AddObject** node.
2. Plug in:
   - **Object**: Your `UObject` or Actor.
   - **Tags**: A set of Gameplay Tags (e.g., `"Object.Enemy"`).
   - **AddedBy**: (optional) the object that initiated the addition.
3. Call (execute) the node.

#### Finding the Nearest Object
1. Create the **FindNearestObject** node.
2. Plug in:
   - **Location**: The point in the world from which you measure the distance.
   - **Tags**: The Gameplay Tags for filtering.
   - **FilterMethod**: Choose `HasAny`, `HasAll`, or `HasAllExact`.
3. The result is the nearest object or `null`.

#### Getting an Object by ID
1. Create the **GetObjectByID** node.
2. Plug in:
   - **ObjectID**: The `FObjectID` returned by `AddObject` or obtained from some other query function.
3. The result is the object or `null`.

#### Removing Multiple Objects by IDs
1. Create the **RemoveObjectsByIDs** node.
2. Plug in:
   - **ObjectIDs**: An array of `FObjectID` references.
3. Execute (call) the node to remove all the listed objects.

---

## ObjectTrackerInterface

**IObjectTrackerInterface** is an interface that any `UObject` must implement for `ObjectTrackerSubsystem` to recognize it. This interface provides functions for pre-/post-add and remove events, plus a key function to retrieve an object’s coordinates (`FVector GetObjectLocation()`).

### Interface Signature

```cpp
UINTERFACE(MinimalAPI)
class UObjectTrackerInterface : public UInterface
{
    GENERATED_BODY()
};

class OBJECTTRACKERPLUGIN_API IObjectTrackerInterface
{
    GENERATED_BODY()

public:
    // Returns the current position of the object (used for nearest-object lookups).
    UFUNCTION(BlueprintCallable, BlueprintNativeEvent, Category = "Object Tracker")
    FVector GetObjectLocation() const;
    virtual FVector GetObjectLocation_Implementation() const { return FVector::ZeroVector; }

    /**
     * Called before adding the object to the tracker.
     * @param AddedBy The object that initiated the addition.
     * @param Tags The Gameplay Tags associated with this object.
     * @return True by default to allow adding the object; return false to cancel.
     */
    UFUNCTION(BlueprintCallable, BlueprintNativeEvent, Category = "Object Tracker|Events")
    bool ObjectPreAdd(UObject* AddedBy, FGameplayTagContainer Tags) const;
    virtual bool ObjectPreAdd_Implementation(UObject* AddedBy, FGameplayTagContainer Tags) const { return true; }

    UFUNCTION(BlueprintCallable, BlueprintNativeEvent, Category = "Object Tracker|Events")
    void ObjectPostAdd(UObject* Object, FGameplayTagContainer Tags);
    virtual void ObjectPostAdd_Implementation(UObject* Object, FGameplayTagContainer Tags) {}

    UFUNCTION(BlueprintCallable, BlueprintNativeEvent, Category = "Object Tracker|Events")
    void ObjectPreRemove(UObject* Object, FGameplayTagContainer Tags);
    virtual void ObjectPreRemove_Implementation(UObject* Object, FGameplayTagContainer Tags) {}

    UFUNCTION(BlueprintCallable, BlueprintNativeEvent, Category = "Object Tracker|Events")
    void ObjectPostRemove(UObject* Object, FGameplayTagContainer Tags);
    virtual void ObjectPostRemove_Implementation(UObject* Object, FGameplayTagContainer Tags) {}
};
```
#### Key Method Descriptions
-  **FVector GetObjectLocation() const**
Allows **ObjectTrackerSubsystem** to retrieve the object’s location for correct nearest-object lookups. If you don’t override it, it returns `FVector::ZeroVector`. For an `AActor`, a typical override would return `GetActorLocation()`:
```cpp
virtual FVector GetObjectLocation_Implementation() const override
{
    return GetActorLocation();
}
```
-  **bool ObjectPreAdd(...)**
Called before adding the object to the tracker. If it returns false, the addition is canceled.
```cpp
UFUNCTION(BlueprintCallable, BlueprintNativeEvent, Category = "Object Tracker|Events")
bool ObjectPreAdd(UObject* AddedBy, FGameplayTagContainer Tags) const;

virtual bool ObjectPreAdd_Implementation(UObject* AddedBy, FGameplayTagContainer Tags) const
{
    // By default, return true to allow adding the object
    return true;
}
```
- **void ObjectPostAdd(...)**
Triggers immediately after the object is added—useful for notifications or initialization.

- **void ObjectPreRemove(...)**
Called before an object is removed. Great for cleanup or stopping AI tasks.

- **void ObjectPostRemove(...)**
Called after removal, handy for post-processing (e.g., logging or additional logic).

---

## Using in C++

This section covers how to implement and use the **ObjectTrackerPlugin** in C++.

### Implementing the Interface

To have your C++ class recognized by the `ObjectTrackerSubsystem`, you’ll need to implement the `IObjectTrackerInterface`:

```cpp
#include "ObjectTrackerInterface.h"
#include "GameplayTagContainer.h"
#include "MyTrackedActor.generated.h"

UCLASS()
class AMyTrackedActor : public AActor, public IObjectTrackerInterface
{
    GENERATED_BODY()

public:
    // Override to return the actual location of this actor
    virtual FVector GetObjectLocation_Implementation() const override
    {
        return GetActorLocation();
    }

    // Called before the actor is added to the tracker
    virtual bool ObjectPreAdd_Implementation(UObject* AddedBy, FGameplayTagContainer Tags) const override
    {
        // Example: Always allow adding
        return true;
    }

    // Called immediately after the actor is added to the tracker
    virtual void ObjectPostAdd_Implementation(UObject* Object, FGameplayTagContainer Tags) override
    {
        // Do something after being tracked
    }

    // Called before the actor is removed from the tracker
    virtual void ObjectPreRemove_Implementation(UObject* Object, FGameplayTagContainer Tags) override
    {
        // Cleanup or stop AI logic
    }

    // Called after the actor is removed from the tracker
    virtual void ObjectPostRemove_Implementation(UObject* Object, FGameplayTagContainer Tags) override
    {
        // Any post-removal actions
    }
};
```

### Working with the Subsystem

Obtain the subsystem like this:
```cpp
UObjectTrackerSubsystem* ObjectTracker = GetWorld()->GetSubsystem<UObjectTrackerSubsystem>();
```
**Example: Adding an Object**
```cpp
FGameplayTagContainer Tags;
Tags.AddTag(FGameplayTag::RequestGameplayTag("Object.Enemy"));

FObjectID ObjectID = ObjectTracker->AddObject(this, Tags);
```
**Example: Finding the Nearest Object**
```cpp
FVector Location = GetActorLocation();
UObject* Nearest = ObjectTracker->FindNearestObject(Location, Tags, EObjectTrackerFilterMethod::HasAny);
if (Nearest)
{
    UE_LOG(LogTemp, Log, TEXT("Found object: %s"), *Nearest->GetName());
}
```
**Example: Getting an Object by ID**
```cpp
UObject* TrackedObject = ObjectTracker->GetObjectByID(ObjectID);
if (TrackedObject)
{
    UE_LOG(LogTemp, Log, TEXT("Retrieved object: %s"), *TrackedObject->GetName());
}
```
**Example: Removing Multiple Objects by IDs**
```cpp
TArray<FObjectID> ObjectIDs = ObjectTracker->GetAllTrackedObjectIDs();
ObjectTracker->RemoveObjectsByIDs(ObjectIDs);
```
---

# ObjectTrackerPlugin Function List

Below is a detailed list of the main functions provided by the **ObjectTrackerSubsystem**, along with their signatures and explanations.

---

## `AddObject(...)`

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Management")
FObjectID AddObject(UObject* Object, FGameplayTagContainer Tags, UObject* AddedBy = nullptr);
```
**What It Does**\
Registers a new `UObject` in the system with a set of `Gameplay Tags`. The optional parameter `AddedBy` indicates who initiated the addition (which can be useful for internal logic).

**How It Works**

1.  Validates `Object`.
2.  If the object implements `IObjectTrackerInterface`, calls `ObjectPreAdd`.
    -   If `ObjectPreAdd` returns `false`, the addition is canceled.
3.  Generates a unique `uint32` ID from `Object->GetUniqueID()`.
4.  If this ID already exists in the `ObjectMap`, returns the existing `FObjectID`.
5.  Otherwise, adds the new entry to `ObjectMap`.
6.  If the object implements `IObjectTrackerInterface`, calls `ObjectPostAdd`.
7.  Returns the `FObjectID`.

**Parameters**

-   `UObject* Object`: The object to be tracked.
-   `FGameplayTagContainer Tags`: The set of Gameplay Tags associated with this object.
-   `UObject* AddedBy`: *(optional)* The entity responsible for adding the object.

**Return Value**

-   `FObjectID`: The unique ID generated or retrieved for this object.

* * * * *

`RemoveObject(...)`
-------------------

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Management")
void RemoveObject(FObjectID ObjectID);
```

**What It Does**\
Removes the object with the specified `ObjectID` from the tracker.

**How It Works**

1.  Checks whether `ObjectMap` contains an entry for `ObjectID`.
2.  If it does not exist, logs a warning and returns.
3.  If it exists and the object implements `IObjectTrackerInterface`, calls `ObjectPreRemove`.
4.  Removes the entry from `ObjectMap`.
5.  If the object implements `IObjectTrackerInterface`, calls `ObjectPostRemove`.

**Parameters**

-   `FObjectID ObjectID`: The ID of the tracked object to remove.

**Return Value**

-   **None** (the function returns `void`).

* * * * *

`RemoveObjectsByTags(...)`
--------------------------

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Management")
void RemoveObjectsByTags(FGameplayTagContainer Tags, EObjectTrackerFilterMethod FilterMethod = EObjectTrackerFilterMethod::HasAny);`
```

**What It Does**\
Removes all tracked objects whose tags satisfy the specified `Tags`, using the given `FilterMethod`.

**How It Works**

1.  Iterates through `ObjectMap`.
2.  For each entry, checks if the object's tags match based on `FilterMethod`:
    -   `HasAny`: The object has at least one of the tags.
    -   `HasAll`: The object has all of the tags.
    -   `HasAllExact`: The object's tags match exactly.
3.  If the tags match and the object implements `IObjectTrackerInterface`, calls `ObjectPreRemove`.
4.  Removes matching objects from `ObjectMap`.
5.  Calls `ObjectPostRemove` for each removed object if it implements the interface.

**Parameters**

-   `FGameplayTagContainer Tags`: The set of tags used for filtering.
-   `EObjectTrackerFilterMethod FilterMethod`: The filtering method (defaults to `HasAny`).

**Return Value**

-   **None** (the function returns `void`).

* * * * *

`ParallelRemoveObjectsByTags(...)`
----------------------------------

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Management")
void ParallelRemoveObjectsByTags(FGameplayTagContainer Tags, EObjectTrackerFilterMethod FilterMethod = EObjectTrackerFilterMethod::HasAny);`
```

**What It Does**\
Performs the same operation as `RemoveObjectsByTags`, but leverages multi-threading (`ParallelFor`) to improve performance when removing many objects at once.

**How It Works**

1.  Collects all object IDs that match the specified tags and filtering method.
2.  Calls `ObjectPreRemove` on each matching object (if applicable).
3.  In parallel, removes all identified objects from `ObjectMap`.
4.  Calls `ObjectPostRemove` (if the object implements `IObjectTrackerInterface`) for each removed object.

**Parameters**

-   `FGameplayTagContainer Tags`: The tags used for filtering.
-   `EObjectTrackerFilterMethod FilterMethod`: The tag-checking method (defaults to `HasAny`).

**Return Value**

-   **None** (the function returns `void`).

* * * * *

`RemoveObjectsByIDs(...)`
-------------------------

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Management")
void RemoveObjectsByIDs(const TArray<FObjectID>& ObjectIDs);`
```

**What It Does**\
Removes multiple objects from the tracker in a single operation, using an array of their `FObjectID` values.

**How It Works**

1.  Iterates over each ID in `ObjectIDs`.
2.  If the object is found in `ObjectMap` and it implements `IObjectTrackerInterface`, calls `ObjectPreRemove`.
3.  Removes the object from `ObjectMap`.
4.  Calls `ObjectPostRemove` (if applicable).

**Parameters**

-   `const TArray<FObjectID>& ObjectIDs`: An array of IDs for the objects to remove.

**Return Value**

-   **None** (the function returns `void`).

* * * * *

`FindObjectByTags(...)`
-----------------------

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Query")
UObject* FindObjectByTags(FGameplayTagContainer Tags, EObjectTrackerFilterMethod FilterMethod = EObjectTrackerFilterMethod::HasAny);`
```

**What It Does**\
Finds the **first** object whose tags match the provided `Tags` based on `FilterMethod`.

**How It Works**

1.  Iterates through `ObjectMap`.
2.  Checks if each object's tags match the given criteria.
3.  Returns the first matching object or `nullptr` if none are found.
4.  Logs a warning if no matches are found.

**Parameters**

-   `FGameplayTagContainer Tags`: The tags to check.
-   `EObjectTrackerFilterMethod FilterMethod`: The method of tag checking (defaults to `HasAny`).

**Return Value**

-   `UObject*`: The first matching object, or `nullptr` if none match.

* * * * *

`FindAllObjectsByTags(...)`
---------------------------

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Query")
TArray<UObject*> FindAllObjectsByTags(FGameplayTagContainer Tags, EObjectTrackerFilterMethod FilterMethod = EObjectTrackerFilterMethod::HasAny);`
```

**What It Does**\
Returns an array of **all** objects that match the specified tags and filter method.

**How It Works**

1.  Iterates through `ObjectMap`.
2.  Collects all objects whose tags match `Tags` (depending on `FilterMethod`).
3.  Returns the resulting array.
4.  Logs a warning if no objects are found.

**Parameters**

-   `FGameplayTagContainer Tags`: The tags used for filtering.
-   `EObjectTrackerFilterMethod FilterMethod`: The filter method (defaults to `HasAny`).

**Return Value**

-   `TArray<UObject*>`: An array of matching objects. This array can be empty if no matches are found.

* * * * *

`ParallelFindAllObjectsByTags(...)`
-----------------------------------

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Query")
TArray<UObject*> ParallelFindAllObjectsByTags(FGameplayTagContainer Tags, EObjectTrackerFilterMethod FilterMethod = EObjectTrackerFilterMethod::HasAny);`
```

**What It Does**\
Works like `FindAllObjectsByTags`, but filters objects in parallel to speed up searches when you have large numbers of tracked objects.

**How It Works**

1.  Gathers all `(Key, FTargetInfo)` pairs from `ObjectMap`.
2.  Splits them into chunks based on the available CPU cores.
3.  Each chunk is processed in parallel, checking tags against `Tags` using the specified `FilterMethod`.
4.  Collects the results from all threads into a final array.
5.  Logs a warning if no matches are found.

**Parameters**

-   `FGameplayTagContainer Tags`: The tags used for filtering.
-   `EObjectTrackerFilterMethod FilterMethod`: The filter method (defaults to `HasAny`).

**Return Value**

-   `TArray<UObject*>`: An array of objects that match the filter conditions.

* * * * *

`FindNearestObject(...)`
------------------------

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Query")
UObject* FindNearestObject(FVector Location, FGameplayTagContainer Tags, EObjectTrackerFilterMethod FilterMethod = EObjectTrackerFilterMethod::HasAny);`
```

**What It Does**\
Finds the object that is closest to a specified location and matches the given tags.

**How It Works**

1.  Iterates through `ObjectMap`.
2.  Verifies the object's tags match your filter.
3.  If the object implements `IObjectTrackerInterface`, calls `GetObjectLocation()` to get its location.
4.  Measures the distance to `Location`.
5.  Tracks whichever object is closest.
6.  Returns the nearest object or `nullptr` if no matches are found.

**Parameters**

-   `FVector Location`: The reference point for measuring distance.
-   `FGameplayTagContainer Tags`: The tag set for filtering.
-   `EObjectTrackerFilterMethod FilterMethod`: The method for tag checking.

**Return Value**

-   `UObject*`: The nearest matching object, or `nullptr` if none match.

* * * * *

`ParallelFindNearestObject(...)`
--------------------------------

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Query")
UObject* ParallelFindNearestObject(FVector Location, FGameplayTagContainer Tags, EObjectTrackerFilterMethod FilterMethod = EObjectTrackerFilterMethod::HasAny);`
```

**What It Does**\
Performs the same task as `FindNearestObject` but splits the search into parallel tasks to accelerate the process for large datasets.

**How It Works**

1.  Gathers all `(Key, FTargetInfo)` pairs from `ObjectMap`.
2.  Divides them into chunks (e.g., equal to the number of processor cores).
3.  Each chunk is processed in a parallel thread, finding the nearest object in that subset.
4.  Combines thread results to determine the overall nearest object.
5.  Returns `nullptr` if no objects match the tags or are valid.

**Parameters**

-   `FVector Location`: The point from which to calculate distance.
-   `FGameplayTagContainer Tags`: The tags required for filtering.
-   `EObjectTrackerFilterMethod FilterMethod`: The filter method (defaults to `HasAny`).

**Return Value**

-   `UObject*`: The nearest object found, or `nullptr` if no matches exist.

* * * * *

`GetObjectByID(...)`
--------------------

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Query")
UObject* GetObjectByID(FObjectID ObjectID);`
```

**What It Does**\
Retrieves the object corresponding to a specified `FObjectID`.

**How It Works**

1.  Looks for `ObjectID` in the `ObjectMap`.
2.  If found and valid, returns a pointer to the object.
3.  Otherwise, logs a warning and returns `nullptr`.

**Parameters**

-   `FObjectID ObjectID`: The ID for the tracked object you want to retrieve.

**Return Value**

-   `UObject*`: The tracked object, or `nullptr` if not found or invalid.

* * * * *

`CleanInvalidObjects(...)`
--------------------------

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Management")
void CleanInvalidObjects();`
```

**What It Does**\
Cleans up all invalid objects from the tracker---objects that are no longer valid (e.g., destroyed Actors).

**How It Works**

1.  Iterates through `ObjectMap`.
2.  Identifies entries referring to invalid objects.
3.  For each invalid entry, if the object implements `IObjectTrackerInterface`, calls `ObjectPreRemove` followed by removal, then `ObjectPostRemove`.
4.  Removes the invalid entries from `ObjectMap`.
5.  Logs how many objects were removed.

**Parameters**

-   **None** (the function takes no parameters).

**Return Value**

-   **None** (the function returns `void`).

* * * * *

`GetAllTrackedObjects(...)`
---------------------------

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Query")
TArray<UObject*> GetAllTrackedObjects();`
```

**What It Does**\
Returns an array of all valid, currently tracked objects.

**How It Works**

1.  Iterates through `ObjectMap`.
2.  Collects every valid object into a result array.
3.  Returns that array.

**Parameters**

-   **None**

**Return Value**

-   `TArray<UObject*>`: A list of all valid objects currently tracked.

* * * * *

`GetAllTrackedObjectIDs(...)`
-----------------------------

```cpp
UFUNCTION(BlueprintCallable, Category = "Object Tracker|Query")
TArray<FObjectID> GetAllTrackedObjectIDs();`
```

**What It Does**\
Returns an array of `FObjectID` entries for all valid objects that are currently tracked.

**How It Works**

1.  Iterates through `ObjectMap`.
2.  For each valid object, adds its `FObjectID` to a result array.
3.  Returns that array.

**Parameters**

-   **None**

**Return Value**

-   `TArray<FObjectID>`: A list of unique IDs corresponding to every tracked object.

---

## Summary

- **ObjectTrackerPlugin** is a versatile subsystem for managing `UObject` instances in Unreal Engine. It offers:
Efficient addition and removal of objects with Gameplay Tags.
- Fast **lookups** by `uint32` IDs.
- Advanced **queries** for finding objects by tags, nearest position, or all tracked objects/IDs.
- **Parallel operations** for high performance in large-scale projects.
- **Maintenance** tools like cleaning invalid objects.

If your project requires fast, reliable object tracking (e.g., for AI, gameplay systems, or procedural generation), this plugin integrates seamlessly and boosts performance with its optimized lookups and parallel processing.



