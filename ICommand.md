Die Engine arbeitet intern mit Commands. Alle konkreten Commands wie z.B "PlayCommand", "MoveCommand", "SelectCommand" erben von BaseCommand. BaseCommand implementiert ICommand um Redundanz im Code zu vermeiden - dieses Muster zieht sich durch die gesamte Codebase.

Die Engine exposed lediglich zwei Einstiegspunkte für einen Konsumenten:

1) TryExecute (ICommand, IPlayer)
2) TryProvideTarget (ITargetable, IPlayer)

TryExecute-Methode verlangt ein ICommand und das IPlayer Objekt von demjenigen, der das Command ausführen möchte.
TryProvideTarget bietet die Möglichkeit Targets für Effekte auszuwählen, die es benötigen. Wenn sich die Engine nicht im Targeting-Modus befindet, wird diese Methode immer ein GameActionResult 'NotInTargetingMode' zurückgeben.