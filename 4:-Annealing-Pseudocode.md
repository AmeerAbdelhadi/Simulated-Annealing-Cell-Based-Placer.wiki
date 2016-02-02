```
CurrentTemperature = InitialTemperature
BestCost           = Cost(CurrentPlacement)
WHILE (CurrentTemperature > FreezingTemperature) DO
  FOR MovesPerTemperature iteraions DO
    OldCost = Cost(CurrentPlacement)
    Generate random integers Place1 and Place2 in [0,GridColumns*GridRows-1]
    Swap Place1 and Place2 places in floorplan	// Swap random places
    NewCost = Cost(CurrentPlacement)
    Gain = NewCost - OldCost
    IF (Gain < 0) THEN	// Bad move, but may be taken
      RandomFloat = Random float number in [0,1]
      IF (RandomFloat >= Exponent(Gain/CurrentTemperature) THEN
        Swap Place1 and Place2 placement in floorplan // Undo swap by reswap
      END
    ELSE	// Good move
      IF (NewCost < BestCost) THEN	// Check if the best
        BestPlacement = CurrentPlacement
        BestCost      = Cost(CurrentPlacement)
      END IF
    END IF
  END FOR
  CurrentTemperatue *= CoolingRate	// Cool temperature
END WHILE
```