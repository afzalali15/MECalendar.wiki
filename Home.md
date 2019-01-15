Welcome to the MECalendar wiki!

# Version 0.1.5
_**Now you can control selection of previous dates**_
```xml
...
DisablePreviousDates="true"
...
```

Default : false

**If you don't want old dates to be clickable, make DisablePreviousDates => true in XAML**

***



# Version 0.1.1
_**Added DateSelected and MonthChanged Command**_
```xml
DateSelected="{Binding DateSelectedCommand}"
MonthChanged="{Binding MonthChangedCommand}"
```

`public ICommand DateSelectedCommand { get; set; }`<br>
Inside .ctor<br>
`DateSelectedCommand = new Command<DateSelectionArgs>(HandleDateSelected);`<br>

```cs
 public class DateSelectionArgs : EventArgs
    {
        public DateTime SelectedDate { get; set; }
        public List<CalendarEvent> Events { get; set; }
    }
```

**You will get Information related to Selected DateTime and Events attached to that date.**


