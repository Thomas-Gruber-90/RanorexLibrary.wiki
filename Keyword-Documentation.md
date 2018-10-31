## Run Application
Starts a desktop application.

Parameters:
- **Required**: Path to the executable file to start.
- Optional: List of command line arguments that should be passed to the application.
- Optional: The working directory for the application.
- Optional: `True` if the application should be started in maximized window mode, `False` otherwise.

Examples:
```
Run Application    calc.exe
```
```
Run Application    yourApp.exe    /help    C:\\path\\to\\yourWorkingDirectory    False
```

## Close Application
Closes an application that contains the specified UI element.

Parameters:
- **Required**: RanoreXPath to an element in the application that should get closed.
- Optional: Grace period in ms. After this period, the application will be killed. When set to `0`, the application won't be killed.

Example:
```
Close Application    /winapp[@packagename='Microsoft.WindowsCalculator']    500
```

## Click
Performs a mouse click on a UI element.

Parameters:
- **Required**: RanoreXPath of the element that should get clicked.
- Optional: The location where the element should be clicked. Possible values: `Center`, `CenterLeft`, `CenterRight`, `LowerCenter`, `LowerRight`, `LowerLeft`, `UpperCenter`, `UpperLeft`, `UpperRight`.
- Optional: Which mouse button should be clicked. Possible values are listed on the corresponding [.NET framework page](https://msdn.microsoft.com/de-de/library/system.windows.forms.mousebuttons(v=vs.110).aspx).
- Optional: The duration of the mouse click in ms.
- Optional: Number of clicks that should be performed.

Examples:
```
Click    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']
```
```
Click    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']    UpperLeft
```
```
Click    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']    UpperLeft    ${EMPTY}    350
```
```
Click    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']    ${EMPTY}    ${EMPTY}    ${EMPTY}    2
```

## Right Click
Performs a Right click on an element. Equivalent to the `Click` keyword with `Right` as mouse button parameter.

Parameters:
- **Required**: RanoreXPath of the element that should get clicked.
- Optional: The location where the element should be clicked. Possible values: `Center`, `CenterLeft`, `CenterRight`, `LowerCenter`, `LowerRight`, `LowerLeft`, `UpperCenter`, `UpperLeft`, `UpperRight`.
- Optional: The duration of the mouse click in ms.
- Optional: Number of clicks that should be performed.

Examples:
```
Right Click    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']
```
```
Right Click    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']    UpperLeft
```
```
Right Click    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']    UpperLeft    350
```
```
Right Click    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']    ${EMPTY}    ${EMPTY}    2
```

## Double Click
Performs a double click on an element. Equivalent to the `Click` keyword with the last parameter set to `2`.

Parameters:
- **Required**: RanoreXPath of the element that should get clicked.
- Optional: The location where the element should be clicked. Possible values: `Center`, `CenterLeft`, `CenterRight`, `LowerCenter`, `LowerRight`, `LowerLeft`, `UpperCenter`, `UpperLeft`, `UpperRight`.
- Optional: Which mouse button should be clicked. Possible values are listed on the corresponding [.NET framework page](https://msdn.microsoft.com/de-de/library/system.windows.forms.mousebuttons(v=vs.110).aspx).
- Optional: The duration of the mouse click in ms.

Examples:
```
Double Click    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']
```
```
Double Click    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']    UpperRight    Right    100
```

## Mouse Down
Performs a mouse down action on an element. Is usually followed by a mouse move and a mouse up action, often to perform drag and drop operations.

Parameters:
- **Required**: RanoreXPath of the element that should get clicked.
- Optional: The location where the element should be clicked. Possible values: `Center`, `CenterLeft`, `CenterRight`, `LowerCenter`, `LowerRight`, `LowerLeft`, `UpperCenter`, `UpperLeft`, `UpperRight`.
- Optional: Which mouse button should be clicked. Possible values are listed on the corresponding [.NET framework page](https://msdn.microsoft.com/de-de/library/system.windows.forms.mousebuttons(v=vs.110).aspx).
- Optional: The duration of the mouse movement to the click location in ms.

Examples:
```
Mouse Down    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']
```
```
Mouse Down    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']    LowerRight    Right    250
```

## Mouse Move
Moves the mouse cursor to an element. Useful for drag and drop operations and to trigger hover-functionality.

Parameters:
- **Required**: RanoreXPath of the element that the mouse cursor is moved to.
- Optional: The location where the element should be clicked. Possible values: `Center`, `CenterLeft`, `CenterRight`, `LowerCenter`, `LowerRight`, `LowerLeft`, `UpperCenter`, `UpperLeft`, `UpperRight`.
- Optional: The duration of the mouse move in ms.

Examples:
```
Mouse Move    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']
```
```
Mouse Move    /winapp[@packagename='Microsoft.WindowsCalculator']//button[@automationid='num1Button']    UpperRight    150
```

## Mouse Up
Performs a mouse up action. Usually preceded by a mouse down action.

Parameters:
- Optional: RanoreXPath of the element on which the mouse up action should be performed. Action is performed on current cursor location, if the RanoreXPath is omitted.
- Optional: Which mouse button should be clicked. Possible values are listed on the corresponding [.NET framework page](https://msdn.microsoft.com/de-de/library/system.windows.forms.mousebuttons(v=vs.110).aspx).
- Optional: The location where the element should be clicked. Possible values: `Center`, `CenterLeft`, `CenterRight`, `LowerCenter`, `LowerRight`, `LowerLeft`, `UpperCenter`, `UpperLeft`, `UpperRight`.
- Optional: The duration of the mouse movement to the end location in ms.

Examples:
```
Mouse Up
```
```
Mouse Up    [@packagename='Microsoft.WindowsCalculator']//button[@automationid='num2Button']
```
```
Mouse Up    [@packagename='Microsoft.WindowsCalculator']//button[@automationid='num2Button']    Right    UpperLeft    100
```
