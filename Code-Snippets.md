# Code used in game
This page shows code that is used to calculate diiferent things in game, with some explanation<br/>
### Why look at this page?
This page has same code as code in repo but with explantions and without need to search through files
***
### Contents
* [Power Output for generator](https://github.com/CreativeMetalCat/Survivor/wiki/Code-Snippets/_edit#power-output-for-generator)
* [Power Distribution](https://github.com/CreativeMetalCat/Survivor/wiki/Code-Snippets/_edit#power-distribution)
* [Adding Items](https://github.com/CreativeMetalCat/Survivor/wiki/Code-Snippets/_edit#adding-items)
* [Removing Items](https://github.com/CreativeMetalCat/Survivor/wiki/Code-Snippets/_edit#removing-items)
* [Dropping Items](https://github.com/CreativeMetalCat/Survivor/wiki/Code-Snippets/_edit#dropping-items)
* [Setting Current Tool](https://github.com/CreativeMetalCat/Survivor/wiki/Code-Snippets/_edit#tool-add)
* [Removing Tool](https://github.com/CreativeMetalCat/Survivor/wiki/Code-Snippets/_edit#tool-remove)
* [Dropping Tool](https://github.com/CreativeMetalCat/Survivor/wiki/Code-Snippets/_edit#tool-drop)
## Power output for generator
    CurrentPowerOutput = Fuel.FuelEfficiency * ItemMass;
    if (CurrentPowerOutput > MaxPowerOutput) { CurrentPowerOutput = MaxPowerOutput; }
    BurnedFuelTime += UpdateTime;
		if (BurnedFuelTime >= Fuel.MaxBurnTime)
		{
			OnFuelEnded.Broadcast();
			CurrentPowerOutput = 0;
			BurnedFuelTime = 0;
			bHasFuel = false;
			ClearFuelData();
			return;
		}


***

## Power distribution
### go through list of connected actors and call for their update<br/>
    for (int i = 0; i < ConnectedActors.Num(); i++)
    {
				if (Cast<UElectricityConsumerComponent>(ConnectedActors[i]->GetComponentByClass(ConsumerClass)) != nullptr)
				{
					float power = CalculateAmountOfPowerForConsumer(i);
					Cast<UElectricityConsumerComponent>(ConnectedActors[i]->GetComponentByClass(ConsumerClass))->CurrentAmountOfPower = (power >= Cast<UElectricityConsumerComponent>(ConnectedActors[i]->GetComponentByClass(ConsumerClass))->NeededAmountOfPower) ? Cast<UElectricityConsumerComponent>(ConnectedActors[i]->GetComponentByClass(ConsumerClass))->NeededAmountOfPower : power;
				}
     }

### Caclulate amount of power for one connected unit using it's connection id
    float UElectricityGeneratorComponent::CalculateAmountOfPowerForConsumer(int id)
    {
	if (ConnectedActors.Num() > 0)
	{
		if (ConnectedActors.IsValidIndex(id))
		{
			float Result = CurrentPowerOutput;
			for (int i = 0; i <= id; i++)
			{
				if (Cast<UElectricityConsumerComponent>(ConnectedActors[i]->GetComponentByClass(ConsumerClass)) != nullptr)
				{
					if (Result < Cast<UElectricityConsumerComponent>(ConnectedActors[i]->GetComponentByClass(ConsumerClass))->NeededAmountOfPower&& Result>0 && i == id)
					{
						return Result;
					}
					else
					{
						Result -= Cast<UElectricityConsumerComponent>(ConnectedActors[i]->GetComponentByClass(ConsumerClass))->NeededAmountOfPower;
						if (Result < 0)
						{

							Result = 0.f;
							return Result;
						}
					}
				}
			}
			return Result;
		}
		else
		{
			return 0.f;
		}
	}
	else
	{
		return 0.0f;
	}
}


***

## Adding Items
### This function is the one that is responsible for adding and notifying
    bool UInventoryComponent::AddItemUsingSize(int StackSize, int valueToAdd, FItemInfo info, bool PickedUp)
    {

    int stackAmount = StackSize;
    for (int i = 0; i < Items.Num(); i++)
    {
        if (Items[i].Name == info.Name && Items[i].Amount < stackAmount)
        {
            if ((stackAmount - Items[i].Amount) < valueToAdd)
            {
                valueToAdd -= (stackAmount - Items[i].Amount);
                Items[i].Amount += (stackAmount - Items[i].Amount);
            }
            else if ((stackAmount - Items[i].Amount) == valueToAdd)
            {
                Items[i].Amount += (stackAmount - Items[i].Amount);
                valueToAdd = 0;
                OnItemAdded.Broadcast(info, PickedUp);              
                return true;
            }
            else
            {
                Items[i].Amount += valueToAdd;
                valueToAdd = 0;
                OnItemAdded.Broadcast(info, PickedUp);               
                return true;
            }
        }
    }
    if (info.Amount > stackAmount)
    {
        TArray<FItemInfo> itemsToAdd;
        int value = valueToAdd;
        while ((value - stackAmount) > 0)
        {
            itemsToAdd.Add(FItemInfo(info.Name, stackAmount));
            value -= stackAmount;
        }
        if (value > 0)
        {

            itemsToAdd.Add(FItemInfo(info.Name, value));
        }

        for (int j = 0; j < itemsToAdd.Num(); j++) { OnItemAdded.Broadcast(itemsToAdd[j], PickedUp); }
        Items.Append(itemsToAdd);
    }
    else
    {
        OnItemAdded.Broadcast(info, PickedUp);
        Items.Add(FItemInfo(info.Name, valueToAdd));
    }
    OnInventoryUIUpdateRequested.Broadcast();
    return true;
    }
### Note
Do not call this function, ever. This is only to be used inside `bool UInventoryComponent::AddItem(FItemInfo info,bool PickedUp)` function. <br/>
Reason: `bool UInventoryComponent::AddItem(FItemInfo info,bool PickedUp)` attempts to load data from  item data table, that contains info like stack amount

***

## Removing items
    bool UInventoryComponent::RemoveItem(FItemInfo info)
    {
    if (Items.Num() > 0 && info.Amount > 0)
    {

        int value = 0;
        TArray<int> indeciesToRemove;
        for (int i = 0; i < Items.Num(); i++)
        {
            if (Items[i].Name == info.Name)
            {
                if ((info.Amount - value) >= Items[i].Amount)
                {
                    indeciesToRemove.Add(i);
                    value += Items[i].Amount;
                }
                else
                {
                    Items[i].Amount -= (info.Amount - value);
                    value += (info.Amount - value);
                }

                if (value >= info.Amount)
                {

                    for (int o = 0; o < indeciesToRemove.Num(); o++)
                    {
                        OnItemRemoved.Broadcast(Items[indeciesToRemove[o]], indeciesToRemove[o]);
                        Items.RemoveAt(indeciesToRemove[o]);
                    }
                    return true;
                }
            }
        }
        return false;
    }
    return false;
    }




***
## Dropping items
### Note
 Only difference with RemoveItem is the event that is broadcasted, so technically this should be one function with bool parameter,**but** `bool UInventoryComponent::DropItem(FItemInfo info)` was created for a different reason, that is no longer valid and as such exists as copy of `RemoveItem`

    bool UInventoryComponent::DropItem(FItemInfo info)
    {
    if (Items.Num() > 0 && info.Amount > 0)
    {

        int value = 0;
        TArray<int> indeciesToRemove;
        for (int i = 0; i < Items.Num(); i++)
        {
            if (Items[i].Name == info.Name)
            {
                if ((info.Amount - value) >= Items[i].Amount)
                {
                    indeciesToRemove.Add(i);
                    value += Items[i].Amount;
                }
                else
                {
                    Items[i].Amount -= (info.Amount - value);
                    value += (info.Amount - value);
                }

                if (value >= info.Amount)
                {

                    for (int o = 0; o < indeciesToRemove.Num(); o++)
                    {
                        OnItemDropped.Broadcast(Items[indeciesToRemove[o]], indeciesToRemove[o]);
                        Items.RemoveAt(indeciesToRemove[o]);
                    }
                    return true;
                }
            }
        }
        return false;
    }
    return false;
    } 

***

## Tool Add
### Note 
_Tool_ is stored as special `FItemInfo` variable in inventory component, meaning it exists outside of main item array<br/>
This function also moves already equipt tool to the inventory

    bool UInventoryComponent::SetToolInfo(FItemInfo info)
    {
    if (bHasTool) 
    {
       // AddItem(ToolInfo,false); is now replaced by AddToInventory=true
        RemoveTool(ToolInfo,true);
    }
    ToolInfo = info;
    bHasTool = true;
    
    return true;
    }

***

## Tool remove
### Note

    bool UInventoryComponent::RemoveTool(FItemInfo info,bool AddToInventory)
    {
    if (!bHasTool) { return false; }
    else 
    {
        bHasTool = false;
        OnToolRemoved.Broadcast(ToolInfo);     
        if (AddToInventory)
        {
            AddItem(ToolInfo, false);
        }
        ToolInfo = FItemInfo();
        return true;
    }
    }

***
## Tool drop
### Note
    bool UInventoryComponent::DropTool(FItemInfo info)
    {
    if (!bHasTool) { return false; }
    else
    {
        bHasTool = false;
        OnToolDropped.Broadcast(ToolInfo);        
        ToolInfo = FItemInfo();
        return true;
    }
    }

***
