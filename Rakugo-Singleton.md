# References
## Signals
### say (character:Dictionary, text:String)
### step ()
### ask (character:Dictionary, question:String, default_answer:String)
### menu (choices)
### parser_unhandled_regex(key:String, result:RegExMatch)

## Functions
### set_variable(var_name:String, value:Variant)
### get_variable(var_name:String) -> Variant
### has_variable(var_name:String) -> bool
### define_character(char_tag:String, char_name:String)
### get_character(char_tag:string) -> Dictionary
### get_narrator() -> Dictionary
### parser_add_regex_at_runtime(key:String, regex:String)
### parse_script(file_name:String)
### save_game(save_name:String = "quick")
### load_game(save_name:String = "quick")
### is_waiting_step()
### is_waiting_ask_return()
### ask_return(result:Variant)
### is_waiting_menu_return()
### menu_return(index:int)

# Full Exemple