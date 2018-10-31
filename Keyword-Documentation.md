## Run Application
Starts a desktop application.

Parameters:
- **Required**: Path to the executable file to start.
- Optional: List of command line arguments that should be passed to the application.
- Optional: The working directory for the application.
- Optional: `True` if the application should be started in maximized window mode, `False` otherwise.

Example:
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

Example:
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

