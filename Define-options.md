## option(name, description, **config, &block)
All the options can be defined using the `.option` class method. 
It takes 3 arguments and an optional block:
* `name`: Name of the option that will be in the params when initializing the command. Is also used to deduce the option short and long keys if they are not specified.
* `description`: Description of the option that will be diplayed with the help.
* `**config`: Named parameters for configuring the command. Available arguments are
  * `short`: Define the short name of the option(e.g. -v for verbose). Set to false the disable the short name. If short is not specified the first letter of the name will be used.(e.g. If name is `:help` then short will be `-h`).
  * `long`: Same as short but for the long name(e.g. --verbose for verbose). By default it will be the name lowercased. Underscore will be replaced by dash.(e.g. `:add_location => --add-location`
  * `argument`: If the option accept an argument(e.g. -p PORT) use this option to change the name(will only affect the doc). If argument is false then the option will not accept any argument(see `.flag_option`). By default it will be the name uppercased.
 * `argument_optional`: If the option argument is optional or not('--opt [ARG]'). Default: `false`
 * `type`: If you want the option argument to be automaticaly casted to the given type(e.g. type: Float)
* `block`: If you want to do some specific action when parsing. By default it will get the argument value and store it in the output with name as the key. The block takes 3 arguments:
 * `opts`: The optionParser object.
 * `out`: The output hash that will be used to create the command.
 * `value`: The option value. If no argument the value is true.


Simple example:
```ruby
  option :require, 'Require a library'
  # => -r --require REQUIRE           Require a library
```


## flag_option(name, description, **config, &block)
A flag option is just an helper method that set the option argument to be false.
```ruby
  # Bad
  option :verbose, 'Let the console speak', argument: false

  # Good
  flag_option :verbose, 'Let the console speak'
  # => -v --verbose          Let the console speak
```


## Examples

```ruby
  option :require, 'Require a library', argument: 'LIBRARY'
  # => -r --require LIBRARY           Require a library

  flag_option :help, 'Show the help', short: false
  # => --help                         Show the help

  option :add_location, 'Add a new location', short: false
  # => --add-location ADD_LOCATION    Add a new location
```

## list_option(name, description, **config)
This is for options that can be reused multiple times in the CL. Instead of saving only the last use it will store every value in an array.
This is equivalent
```ruby
# Using option
option :echo, 'Echo the message' do |opts, out, value|
  out[:echo] ||= []
  out[:echo] << value
end

# Using list_option
list_option :echo, 'Echo the message'
```

## list_flag_option(name, description, **config)
Similar to `flag_option` list_flag_option will not expect a value and instead count the number of times the option was used.

Example:
```ruby
list_flag_option :verbose, 'Verbose'

parse('-v --verbose -v')[:verbose] #=> 3
```

## auto_option(name, usage, &block)
This parse a usage string and deduce the short, long, argument, description of the option from it.
When option are very specific and need a lot of customization using the regular `option` method auto_option might be cleaner.
To set the short name just insert -x in the usage
To set the long name just put --xyz in the usage
To specify argument, when defining the long add =argument(or =[argument] if optional)
The description is the combination of all the word remaining.

Example:
```ruby
# Long and unreadable
option :name, 'Set the name', short: '-f', long: '--set-name', argument: 'LAST_NAME', optional_argument: true

# Better shorter
option :name, '-f --set-name=[LAST_NAME] Set the name'
```
