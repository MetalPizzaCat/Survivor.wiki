# Formulas used in game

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