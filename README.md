# Environment Verification Task_Uni

---

## Introduction

In this task I was tasked to create an open an Unreal C++ project, Compile and run it successfully,identify one reflected class and on and one property or function. Then explain how all this works in unreal.

My approach to this was fairly simple as it was something we went though as a class so my approach was just following the tune of my lecturer and learn from there work while understanding why the things work.

This task is important as it helps kick off my basic unreal C++ knowledge as understanding and being able to recognize a class,property and function are some of the base skills a programmer needs and being able to actually run my C++ code in unreal is also vital so I can actually use my code.

---

## 2. Implementation 

```cpp
// Fill out your copyright notice in the Description page of Project Settings.


#include "TestActor.h"

// Sets default values
ATestActor::ATestActor()
{
 	// Set this actor to call Tick() every frame.  You can turn this off to improve performance if you don't need it.
	PrimaryActorTick.bCanEverTick = true;

}

// Called when the game starts or when spawned
void ATestActor::BeginPlay()
{
	Super::BeginPlay();
	
}

// Called every frame
void ATestActor::Tick(float DeltaTime)
{
	Super::Tick(DeltaTime);

}

void ATestActor::SayHello()
{
	UE_LOG(LogTemp, Warning, TEXT("Hello World"));
}

```

Header File

```cpp
// Fill out your copyright notice in the Description page of Project Settings.

#pragma once

#include "CoreMinimal.h"
#include "GameFramework/Actor.h"
#include "TestActor.generated.h"

UCLASS()
class ENVIRONMENTVER_API ATestActor : public AActor
{
	GENERATED_BODY()
	
public:	
	// Sets default values for this actor's properties
	UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "TestActor")
	float speed;
	ATestActor();

protected:
	// Called when the game starts or when spawned
	virtual void BeginPlay() override;

public:	
	// Called every frame
	virtual void Tick(float DeltaTime) override;

	UFUNCTION(BLueprintCallable, Category = "TestActor")
	void SayHello();

};
```
Cpp File

This tasks implementation was fairly simple being one of the more basic unreal C++ tasks it this it the first one creating my own custom AActor class that can be inherited from by a blueprint with a basic callable function and an exposed variable that goes to nothing currently as this task is more to prove that I know how to recognize and get these in the first place

The function is "SayHello" has the UFUNCTION identifiers above it to allow it to be called by blueprints and set it under the "TestActor" for organizational purposes. We also have a UPROPERTY set with edit anywhere and blueprint read and write meaning a blueprint can not only access it but also alter it.

![](https://file.garden/aSY-yx_ZmANpQe1l/UniTasks/CustomFunctionUseage.png)

Custom Function In Blueprint Extending off C++ Class

This all works in unreal using a combination of a header and a main file like typically C++ programming with functions,variables and their access modifiers along with declaring any external libaries required with a "#Include". Additionally in unreal C++ if you want your function or variable to be useable in blueprints,or generally alter how unreal treats it, above the function declaration you need to use a UFunction declaration with allows you set multiple different parameters in brackets. Relevant to this project it allows you to make a function "BlueprintCallable" and set a category to find the function under in blueprint node drop down.

---

## Outcome 

The final result is a C++ base class that can be extended from to access a basic speed float and a "SayHello" function. This function will send a warning UE_Log saying hello. 

![](https://file.garden/aSY-yx_ZmANpQe1l/UniTasks/HelloWorld.png)

Log of Outcome working

In this task I have been able to create a C++ unreal project and compile.Along with this I have successfully identified and create one reflected class, property and function.

In this task I was tasked to create an open an Unreal C++ project, Compile and run it successfully,identify one reflected class and on and one property or function. Then explain how all this works in unreal.

---

## Bibliography

Unreal Engine 5.7 Documentation | Unreal Engine 5.7 Documentation | Epic Developer Community (s.d.) At: https://dev.epicgames.com/documentation/en-us/unreal-engine/unreal-engine-5-7-documentation (Accessed  03/12/2025).

Ulibarri, S. S. (2020) Unreal Engine C++: the ultimate developer’s handbook : learn C++ and Unreal Engine by creating a complete action game. United States? Stephen Seth Ulibarri. At: https://go.exlibris.link/k8dVkFcf (Accessed  03/12/2025).


---


