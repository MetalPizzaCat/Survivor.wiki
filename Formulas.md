# Formulas used in game
This page shows code that is used to calculate diiferent things in game, with some explanation<br/>
### Why look at this page?
This page has same code as code in repo but with explantions and without need to search through files
***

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


