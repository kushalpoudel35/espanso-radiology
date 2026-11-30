# Convert Grey Word field to normal text in Microsoft Word
To convert grey word field to normal text, you can select it and press `Ctrl + Shift + F9`.  
Or to convert all fields at once to normal text, you can run a macro.  

1. Open a word document. 
2. Enable Developer mode through options. 
3. In the Developer tab, click Visual Basic.
4. In the left projects pane, right click 'Normal' - insert - module.
5. Paste the following macro code:
```

Sub ConvertAllFieldsToPlainText()

    Dim fld As Field

    For Each fld In ActiveDocument.Fields
        fld.Unlink
    Next fld

    MsgBox "All fields converted to ordinary text."

End Sub

```
6. Press Ctrl + S.
7. Exit the VB editor.
8. Now go to the Developer tab and click Macros. Select the desired macro and click run.
9. That's it!