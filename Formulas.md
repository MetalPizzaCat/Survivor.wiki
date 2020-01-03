# Formulas used in game

## Power output for generator
`CurrentPowerOutput = Fuel.FuelEfficiency * AmountOfFuel * ItemMass;
		if (CurrentPowerOutput > MaxPowerOutput) { CurrentPowerOutput = MaxPowerOutput; }`