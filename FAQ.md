# `SIMPLE` Mode doesn't work in book GUI
You have to change book click commands manually in language files   
Example:   
```"<click:run_command:'/report $player $category $reason'><hover:show_text:'<dark_green>Description: <gradient:gray:white>$description \n\n<yellow>Click to report!'><gold>● <red>$name</hover></click>""```   
to:   
```"<click:run_command:'/report $player $reason'><hover:show_text:'<dark_green>Description: <gradient:gray:white>$description \n\n<yellow>Click to report!'><gold>● <red>$name</hover></click>"```   