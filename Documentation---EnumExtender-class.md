# `static void AddDeclaration(Type enm, string name)`
Adds a declaration to an internal list. This will be applied the next time `ExtendEnumsAgain` is called. Do not call this method before EnumExtender's `OnLoad`. This method will never throw an exception.

## `static void ExtendEnumsAgain()`
Processes declarations added by `AddDeclaration`. If the extension succeeds, all declarations added by `AddDeclaration` will be available by the end of this method. Do not call this method before EnumExtender's `OnLoad`. This method will never throw an exception, including if the extension fails (the exception is caught and logged).

Avoid calling this excessively. Each time this is called, any enums that need extending _get duplicated_, which isn't particularly memory-efficient.

## `static T ConvertEnum<T>(Enum frm) where T : struct, IComparable, IConvertible, IFormattable`
Do not call this method if `T` is not an enum type. If `frm` is not a defined value in its enum, a default for `T` returned by `GetDefault<T>` is used. Otherwise, `frm` is converted to a string, then interpreted as a `T`. If this fails, a default for `T` returned by `GetDefault<T>` is used.

The intended use of this method is for using extended enums in switch/case by converting a value of an existing enum into a new enum that includes the names of values added through extension. The resulting value can be used in a `switch` statement with `case`s for values not present in the original enum, which is normally not permitted as the numerical values of these are not known until runtime.

## `static T GetDefault<T>() where T : struct, IComparable, IConvertible, IFormattable`
Do not call this method if `T` is not an enum type. This method returns a value in `T` which is not defined. If there is no such value, it may return any value in `T`.

The intended use of this method is to create a value that triggers the `default:` branch of a `switch` statement, provided that this `switch` statement only uses named values. It is used in `ConvertEnum` if the enum being converted to does not contain the value being converted.